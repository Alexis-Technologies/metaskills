# wrpc patterns: a complete realtime service

Read this when building or reviewing a service on `@alexify/wrpc` 5.x. The files below were run
together on Node.js 24 against the real `wrpc` 5.1.0, `kerberos`, `metaschema` and Fastify, over real
sockets. An app writes the same code as ESM TypeScript.

## Packets

wrpc owns the wire. Know the shapes when reading a trace, never write them by hand.

| Packet | Shape |
| --- | --- |
| call | `{ type: 'call', id, method: 'unit/name', args, meta?, auth? }`, `auth` being a credential of the call |
| callback | `{ type: 'callback', id, result }` or `{ ..., error: { code, message, details? } }` |
| event | `{ type: 'event', name: 'unit/name', data }`, no id, both directions |
| subscribe | `{ type: 'subscribe', id, method, args, lastEventId? }` |
| data, end | `{ type: 'data', id, data, eventId? }`, then `{ type: 'end', id, error? }` |
| unsubscribe, cancel | `{ type: 'unsubscribe', id }`, `{ type: 'cancel', id }` |
| ping, pong | `{ type: 'ping' }`, `{ type: 'pong' }` |
| stream | a header packet, then binary chunks that carry the stream id |

Error codes are HTTP numbers on every transport: `400` invalid input, `401` nobody the `auth` policy
knows, `403` refused, `404` unknown method, `408` timeout, `429` limit, `499` cancelled, `503` queue
full, draining or undecided, `500` otherwise. A 4xx message travels. A 5xx message is replaced with the
status text. A `401` says why in `details.reason`: `missing`, `invalid`, `expired` or `revoked`. Without
`auth` a call with no session is a bare `403`. A `503` of a thread group says `worker-lost`,
`worker-queue-full`, `worker-queue-timeout`, `worker-feeds-full` or `worker-unavailable`.

Both ends may speak protoarray instead of JSON: `codec: protoarrayCodec()` from
`@alexify/wrpc/protoarray` on the server and the client. It is negotiated per connection, so a client
without it still gets JSON.

## Authorization policy (`authorize.js`)

`access: 'session'` admits **every** session, so the per-resource decision is the `auth` policy. Its
`authorize` runs once the args are validated, before the queue and `preHandler`, for calls,
subscriptions and inbound events. Only `true` allows, and a procedure that declares no `authz` is refused.

```js
// authorize.js
const { Kerberos, Effect } = require('@alexify/kerberos');

const condition = { match: ({ P, R }) => R.attr.members.includes(P.id) };
const rules = [{ actions: ['read', 'send'], effect: Effect.Allow, roles: ['USER'], condition }];
const roomPolicy = { resourcePolicy: { resource: 'room', version: 'default', rules } };
const kerberos = new Kerberos([roomPolicy], [], { onError: 'deny' });

const createAuthorize = ({ rooms }) => {
  const loadRoom = async ({ room }) => ({ id: room, attr: { members: await rooms.members(room) } });
  const loaders = { __proto__: null, room: loadRoom };

  return async (context, principal, authz, args) => {
    if (context.method === 'system/introspect') return true;
    const load = loaders[authz?.resource];
    if (!load || !authz.action) return false;
    const { roles } = principal;
    if (roles.length === 0) return false;
    const { id, attr } = await load(args);
    const resource = { id, kind: authz.resource, attr };
    const caller = { id: principal.id, roles };
    return kerberos.isAllowed({ principal: caller, resource, action: authz.action });
  };
};

module.exports = { createAuthorize };
```

- `principal` is the session's state, so start sessions with `{ id, roles }` at the top level:
  `startSession(undefined, { id, roles })`. `id` is also the subject of `revoke` and `recheck`, and an
  `expiresAt` there (epoch ms) expires the caller with no store read.
- **It is asked again** for a feed, a `context.join` room and a `context.watch`, with the args of their
  call: every `revalidate` (60 s by default), and at once after `recheck({ subject })`. A lost right ends
  the feed with `403`. A hook runs once and has none of this, so keep rights out of hooks. wrpc before
  4.0 has no `auth`: there the same check is a router-level `preHandler` hook that throws `403`.
- A function that throws an error with no status answers `503` with `reason: 'undecided'`, which a
  client may retry. It never allows. Kerberos throws on an empty `roles`, whatever `onError` says, so
  refuse a session with no roles first.
- `system/introspect` passes the policy too. Without that line `client.load()` gets `403`.
- A procedure any session may call says `auth: { authorize: false }`, as `auth/signOut` does below. The
  identity is still checked.
- A role check that needs no record goes into `preAuthorize(context, principal, authz)`, which runs
  before the payload is parsed. `extra.args` is unvalidated there: never query a database with it.
- A mounted syncom unit declares no `authz`. Mount it as
  `syncom: { ...unit, auth: { authorize: false } }`: its own `scopes` and `authorizeWrite` decide, with the
  same principal.

## Domain errors (`errors.js`)

wrpc carries numeric codes on the wire. It reads the `code` of a `WrpcError`, and of any other error
only a whole number from 400 to 599. A domain error with `code: 'ALX_ERR_PRECONDITION'`, or a driver's
`11000`, reaches the client as `500 Internal Server Error`. Map it once, at the procedure boundary, with
the table and the classes of `error-handling`:

```js
// errors.js
const { WrpcError } = require('@alexify/wrpc');

const { DomainError, DalError } = require('./domain-errors.js');

const WIRE_CODES = {
  ALX_ERR_VALIDATION: 400,
  ALX_ERR_AUTH: 401,
  ALX_ERR_FORBIDDEN: 403,
  ALX_ERR_NOT_FOUND: 404,
  ALX_ERR_CONFLICT: 409,
  ALX_ERR_PRECONDITION: 409,
  ALX_ERR_TOO_LARGE: 413,
  ALX_ERR_LIMIT: 429,
  ALX_ERR_UNAVAILABLE: 503,
  ALX_ERR_TIMEOUT: 504,
};

const withDomainErrors = (handler) => async (context, args) => {
  try {
    return await handler(context, args);
  } catch (error) {
    // A library throws ALX_ERR_VALIDATION too, and there it is a bug of ours: a 500
    const isOwn = error instanceof DomainError || error instanceof DalError;
    const code = isOwn ? WIRE_CODES[error.code] : undefined;
    if (code === undefined) throw error;
    throw new WrpcError(error.message, { code, details: error.details, cause: error });
  }
};

module.exports = { withDomainErrors };
```

It wraps call handlers. An async generator keeps its own `try` / `catch`. Under Fastify a handler's
`statusCode` counts only with `expose: true` or an `FST_` code, so an SDK's `403` stays a `500`.

## Router (`router.js`)

```js
// router.js
const { EventEmitter } = require('node:events');

const wrpc = require('@alexify/wrpc');
const { Schema } = require('@alexify/metaschema');

const { withDomainErrors } = require('./errors.js');

const { defineRouter, procedure, createEventLog, createEventStream, tracked } = wrpc;

const RoomArgs = Schema.from({ room: 'string' });
const text = { type: 'string', length: { min: 1, max: 2000 } };
const SendMessage = Schema.from({ room: 'string', text });

const createChatRouter = ({ rooms }) => {
  const log = createEventLog({ size: 1000 });
  const bus = new EventEmitter();

  const join = async (context, { room }) => {
    const isJoined = await context.join(room); // left when the caller's identity or right ends
    return { room, isJoined };
  };

  const send = async (context, { room, text: body }) => {
    const message = { from: context.principal.id, text: body };
    const id = log.push(message);
    bus.emit(room, tracked(id, message));
    context.server.to(room).except(context.client).emit('chat/message', message);
    return { id };
  };

  const feed = async function* (context, { room }, { lastEventId, signal }) {
    const stream = createEventStream({ signal, highWaterMark: 1000 });
    const listener = (item) => stream.push(item);
    bus.on(room, listener); // before since(), with no await between them: no gap
    try {
      const missed = log.since(lastEventId);
      if (missed === null) yield { type: 'snapshot', items: await rooms.recent(room) };
      else yield* missed;
      yield* stream;
    } finally {
      bus.off(room, listener);
    }
  };

  const signOut = async (context) => context.client.finalizeSession();

  const units = {
    auth: { signOut: procedure({ auth: { authorize: false }, handler: signOut }) },
    chat: {
      auth: { authz: { resource: 'room' } }, // each procedure adds its action
      join: procedure({
        input: RoomArgs,
        auth: { authz: { action: 'read' } },
        handler: withDomainErrors(join),
      }),
      send: procedure({
        input: SendMessage,
        timeout: 5000,
        queue: { concurrency: 10, size: 100, timeout: 1000 },
        auth: { authz: { action: 'send' } },
        handler: withDomainErrors(send),
      }),
      feed: procedure.subscription({
        input: RoomArgs,
        auth: { authz: { action: 'read' } },
        handler: feed,
      }),
    },
  };
  return defineRouter(units);
};

module.exports = { createChatRouter };
```

Details that are easy to get wrong:

- `auth` inside a unit is the unit's policy, so no method may have that name. A unit **named** `auth` is
  fine.
- **A room of a user is joined with `context.join`.** `context.client.join` outlives the user: after a
  logout, an expiry or a lost right the connection still hears the room. When the server takes a
  connection out, the client gets `'rooms-left'` with `{ rooms, code, reason }`.
- `client.rooms` is empty after a reconnect, which is a new server-side client. The client below calls
  `chat/join` again, so the right is asked again. A re-join in `onConnect`, through
  `client.createContext().join(room)`, asks no right: use it for rooms that need none, such as
  `user:<id>`. Dispatch waits for `onConnect`.
- Over WebSocket `startSession` sets no cookie. Log in over HTTP, or the session dies with the socket.
- `output` is not checked unless a level sets `validation: { output: true }`. Turn it on in tests.
- `createEventStream({ signal, highWaterMark })` drops the **oldest** value on overflow and counts it
  in `stream.dropped`. The form `createEventStream(bus, name, options)` shown in `docs/guide/rooms.md`
  does not exist.
- `events.once(client, name)` does not work on a `WrpcClient`: its emitter has no `removeListener`
  and the process crashes on the next `error`. Wrap `client.on` in a promise.

## Auth before the `101` on Fastify (`realtime.js`)

Since 4.0 the upgrade is a request to one Fastify route, `ws.path` or `basePath`. The app's global hooks
run on it, and `handshake` adds hooks of its own. A hook that throws refuses the upgrade with its
status. The Origin gate (`cors.origins`) runs after them. The older way, an `engine` wrapper that
listened for `upgrade` itself, fails at `register` on 4.0.

```js
// realtime.js
const fp = require('fastify-plugin');
const { WrpcError } = require('@alexify/wrpc');
const { wrpcFastify } = require('@alexify/wrpc/fastify');

const realtime = async (fastify, { router, authorize, origins, store, backplane = null }) => {
  const readState = async ({ headers, url }) => {
    const { transport } = fastify.wrpc.sessions;
    const token = transport.read({ headers, url });
    if (!token) return null;
    try {
      return await store.get(token);
    } catch (cause) {
      // A failed store is not a missing session
      throw new WrpcError('Service Unavailable', { code: 503, statusCode: 503, cause });
    }
  };

  const requireSession = async (request) => {
    const state = await readState(request);
    if (!state) throw new WrpcError('Unauthorized', { code: 401, statusCode: 401 });
  };

  const limits = { maxCalls: 64, maxSubscriptions: 16, maxStreams: 8, introspection: 'session' };
  await fastify.register(wrpcFastify, {
    router,
    auth: { authorize, revalidate: 30_000 },
    handshake: { preValidation: requireSession },
    cors: { origins, credentials: true },
    ws: { maxBuffer: 64 * 1024, maxBackpressure: 1024 * 1024 },
    sessions: { store },
    backplane,
    drain: 10_000,
    ...limits,
  });
  if (backplane) fastify.addHook('onClose', () => backplane.close());
};

module.exports = fp(realtime, { name: 'realtime' });
```

Verified answers on the raw socket: no token `401`, unknown token `401`, foreign `Origin` `403`, a
valid session `101`, a store that throws `503`, another path `404`.

- The check at the handshake says who may **connect**. What each call may do is `auth`.
- Leave `handshake` out when anonymous clients must reach a public procedure such as `auth/signIn`.
- With a JWT in place of a session, give `auth` an `authenticate(context, { credential, principal })` that
  returns the principal or `null`, and set `sessions: { transport: bearerTransport() }`.
- A guard that refuses routes with no declared access (`node-access-control`) sees the wrpc routes too:
  list their prefix as reviewed.
- `ws.verifyClient` still **replaces** the Origin gate and is synchronous: a promise is refused with
  `403`. Prefer `handshake`. Outside Fastify it may answer `true` or a status from 400 to 599.
- With `introspection: 'session'` a browser client must have its session at connect, from the cookie.
- A misspelled option is a `ConfigError` at start since 4.0. Start the server once in CI.

## Client (`client.js`)

```js
// client.js
const { WrpcClient } = require('@alexify/wrpc');

const connectChat = async (url, { headers, onMessage, onValue, onEnd }) => {
  const reconnect = { minDelay: 500, maxDelay: 30000, factor: 2, jitter: true };
  const heartbeat = { interval: 20000, timeout: 5000 };
  const retry = { attempts: Infinity, on: [503] };
  const options = { headers, reconnect, heartbeat, retry, callTimeout: 7000 };
  const client = await WrpcClient.connect(url, options);
  const args = { room: 'general' };
  const join = () => client.api.chat.join(args);
  try {
    await client.load('chat');
    client.api.chat.on('message', onMessage); // listeners survive a reconnect
    await join();
  } catch (error) {
    client.close(); // the caller never gets it, and left open it keeps reconnecting
    throw error;
  }
  client.on('reconnect', () => join().catch(onEnd)); // rooms do not survive one
  const feed = client.api.chat.feed.subscribe(args, { onData: onValue, onError: onEnd });
  return { client, feed };
};

module.exports = { connectChat };
```

- Call through `client.api` each time. Units are rebuilt on reconnect.
- In a browser the session cookie rides the upgrade. `headers` is for a Node.js client.
- With a bearer token, use `bearerTransport()` on the server and `bearerAuth()` on the client from
  `@alexify/wrpc/auth`. The token rides a subprotocol offer, never the URL. `bearerAuth({ perCall: true })`
  sends it with every packet, which only a 4.0 server understands.
- **`refresh` renews a credential on a live connection.** It runs on `401`, once for all refused calls, and
  retries each. A refused refresh, or a `401` `revoked`, signs the client out: listen to
  `'signed-out'`. A refresh that failed with a 5xx or a closed socket is tried again and signs nobody out.
  A `403` with `reason: 'forbidden'` is never refreshed.
- The client takes the server's hook phases, in a browser too: `hooks: defineHooks({ onError })` of
  `@alexify/wrpc/hooks`. A bare object is a `ConfigError` since 5.0, and so are `addHook`, `authorize` and
  `principal` on a client without `hooks`.
- **`retry` opens a refused feed again** (4.2): on the way back from a deploy a server that is still
  starting answers 503, and without `retry` the feed is over and `onError` hears it. With it `onError` is
  called once the last attempt was refused. A 401 is still the `refresh`'s.
- **The same policy may run a call twice.** A call in flight when the socket dies ends with a 503 too:
  without `retry` it rejects, with it the call is sent again, though the server may have done it. Every
  call that writes says `client.api.chat.send(message, { retry: false })`, or carries an operation id the
  server deduplicates. So do the calls inside `authenticate` and `refresh`, which have a schedule of
  their own.
- `connect()` rejects when the first connection fails. `WrpcClient.start(url, options)` (5.1) answers a
  client at once: load the units on `'open'`.
- Listen to `'error'`. With no listener every failed attempt is printed, under `logger: false` too.
- wrpc keeps no offline queue. An outbox is the application's, see `js-local-first-sync`.

## Backplane and cluster

```js
const Redis = require('ioredis');
const { createRedisAdapter, createRedisSessionStore } = require('@alexify/wrpc/scaling');

const redis = new Redis(config.redisUrl);
const backplane = createRedisAdapter({ pub: redis });
// subjects: revoke({ subject }) can delete the rows of one user
const store = createRedisSessionStore({ client: redis, ttl: 24 * 3600000, subjects: true });
```

`MemoryBackplane` from the same subpath stands in for Redis in tests: two `Server` instances sharing
one deliver room events to each other. The Redis adapter itself was not run here.

| Concern | wrpc |
| --- | --- |
| Fan-out across instances | `server.to(room).emit()` through the backplane, at-most-once |
| Loss detection | `backplane.gap` log line and `wrpc.server.backplane.gaps`. It detects, it does not replay |
| Guaranteed feed | A subscription over a log or a broker (`brokerFeed` from `/broker`) |
| Cluster-wide counts | `server.cluster.count(room)`, `presence(room)` |
| Find, kick, address | `fetchClients({ room })`, `disconnect({ room })`, `server.sendTo(id, name, data)` |
| Node-to-node | `cluster.sendEvent`, `cluster.respond`, `cluster.ask` |
| End sessions everywhere | `server.rpc.revoke({ subject })`, or `{ token }`. A logout travels by itself under `auth` |
| Notice a changed right now | `server.rpc.recheck({ subject })`, heard by every instance |
| Command authenticity | `cluster: { secret }`, HMAC with replay protection |
| Readiness | `server.rpc.healthy`, false while a backplane subscribe is failing |

Sticky routing is needed only for SSE channels, and only between processes: threads of one process find
the channel (`node-scaling-highload`). A WebSocket reconnect to another instance restores
the session from the shared store, and an event log from another instance answers `since() === null`,
so the handler sends a snapshot.

## Rate limit

`maxCalls` bounds concurrency. A rate is a hook, registered as `onRequest`:

```js
const { WrpcError } = require('@alexify/wrpc');

const rateLimit = (limit, windowMs) => {
  let counts = new Map();
  let start = 0;
  return async ({ session, client }) => {
    const now = Date.now();
    if (now - start >= windowMs) {
      counts = new Map(); // one window for everyone, so the table never outgrows it
      start = now;
    }
    const key = session?.state.id ?? client.meta.remoteAddress;
    const used = (counts.get(key) ?? 0) + 1;
    counts.set(key, used);
    if (used > limit) throw new WrpcError('Rate limit exceeded', { code: 429 });
  };
};
```

- **Key by the user or the address, never by `context.client`**: over HTTP every request is a client of
  its own, and a socket empties its count by reconnecting. Behind a proxy the address is the proxy's.
- `onRequest` runs for calls, subscriptions, events and unknown methods, before access is checked. It is
  handed `(context, head, extra)`, and `head` holds no `args`.
- The counts are one instance's, and each thread that listens is one. Keep them in Redis for a limit across
  instances.
- A limit is a per-call `429` inside a message, not a close code. Limit handshakes with
  `handshake: { config: { rateLimit } }` and `@fastify/rate-limit`.
