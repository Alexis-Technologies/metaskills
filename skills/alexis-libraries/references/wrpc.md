# @alexify/wrpc

RPC protocol for Node.js and browsers: one router of procedures over WebSocket, HTTP, SSE,
WebTransport, WebRTC, worker threads and brokers. Version 5.1.0, tag `v5.1.0`, **Node.js 22+**, no
runtime dependencies, hosts injected. Uses `'use strict'` in `src/`, unlike the other libraries.

| Entry | Holds |
| --- | --- |
| `@alexify/wrpc` | `Server`, `RpcServer`, `WrpcClient`, `connect`, `ClientWsTransport`, `ClientHttpTransport`, `defineRouter`, `procedure`, `tracked`, `createEventLog`, `createEventStream`, `MemorySessionStore`, `WrpcError`, `ConfigError` |
| `/fastify`, `/express`, `/uws` | host adapters, `wrpcFastify` for Fastify |
| `/scaling` | backplanes, `createRedisAdapter`, `createRedisSessionStore` |
| `/broker`, `/broker/redis`, `/broker/nats`, `/broker/amqp`, `/broker/kafka` | message brokers |
| `/auth`, `/auth/gate` | `bearerTransport`, `payloadTransport`, `bearerAuth`, token stores; `createAuthGate` for a WebRTC peer host |
| `/hooks`, `/telemetry` | `defineHooks`, `createTelemetry`: one value for a server and its clients |
| `/protoarray` | `protoarrayCodec`, the negotiated packet codec |
| `/worker`, `/worker/piscina` | thread groups since 4.1, `@experimental`: `createWorkers`, `serveWorker`, `transfer`, `WorkerError`, `ClientWorkerTransport`; `createPiscinaPool` |
| `/worker` in a browser | stable: `WrpcClientProxy` and `ClientEventTransport`, one connection for every tab |
| `/worker/router` | `createRouterHost`, procedures that run in that worker, since 5.1, `@experimental` |
| `/sse`, `/wt`, `/webrtc`, `/ws`, `/engine` | transports and engines: `ClientSseTransport`, `ClientWtTransport`, `ClientRtcTransport` |
| `/encryption`, `/deflate`, `/query` | end-to-end encryption, compression, TanStack Query binding |

## When to choose it

Choose it for realtime: bidirectional calls, subscriptions that resume, rooms, binary streams.

REST stays the default for public and CRUD APIs. Do not move an HTTP API to RPC to save a route
file. In an app, mount wrpc inside Fastify so both share hooks, logging and shutdown.

## Access and rights

| `access` | Without a session | With any session |
| --- | --- | --- |
| `'public'` | runs | runs |
| `'session'` (the default) | 401 under `auth`, 403 without it | runs, if `auth` allows |
| any other value | `procedure()` throws `ConfigError` at build | |

A procedure with no declared `access` is closed to anonymous callers and, with no `auth` policy, **open
to every signed-in user**, whatever their role. Rights belong in `auth`:

```js
const authorize = async (context, principal, authz, args) => {
  if (context.method === 'system/introspect') return true;
  if (!authz?.resource || !authz.action) return false; // no rule, no access
  return canUse(principal, authz, args); // Kerberos: see kerberos.md
};

const router = defineRouter(units, { auth: { authorize } });
```

| Field of `auth` | Meaning |
| --- | --- |
| `authenticate(context, { session, credential, principal })` | returns the principal, or `null` for a 401. Needed for a JWT or for roles read per call. `principal` is `null` for an unknown token: a bare `{ ...principal }` admits it |
| `preAuthorize(context, principal, authz, extra)` | asked before the payload is parsed. `extra.args` is unvalidated |
| `authorize(context, principal, authz, args, extra)` | asked with the validated args, before the queue |
| `authz` | what a unit and a procedure declare. The two are merged |
| `revalidate` | ms between reads of the session row, 60 s by default. `'call'` or `0` (never) |
| `revocation`, `challenge`, `maxCredentialBytes` | server only |

- It is one shape on the server, the router, a unit (its `auth` key) and a procedure, and the lowest
  level that sets a field wins. `auth: { authorize: false }` drops the right and keeps the identity check.
  `auth: false` drops the policy.
- **Only `true` allows.** Anything else is `403` with `reason: 'forbidden'`. A function that throws with no
  status is `503` with `reason: 'undecided'`.
- The principal is the session's state. Start sessions with `{ id, roles }`, and an `expiresAt` (epoch
  ms) if it ends by itself.
- What lasts is asked again at every `revalidate`: a feed, a room of `context.join(room)`, a
  `context.watch()`. They end with 401 or 403.
- `server.rpc.revoke({ subject })` or `{ token }` ends sessions, and `server.rpc.recheck({ subject })`
  asks the rights again after a role changed. Both reach every instance through the backplane. In
  Fastify they are on `fastify.wrpc`, and in a handler on `context.server`.

`docs/guide/router.md` still says in its table that any other `access` value requires a session. It
throws.

## Core API

```js
const { Server, WrpcClient, defineRouter, procedure } = require('@alexify/wrpc');

const send = procedure({
  input: SendMessage, // a metaschema Schema: Standard Schema, no adapter
  timeout: 5000,
  queue: { concurrency: 10, size: 100, timeout: 1000 },
  auth: { authz: { resource: 'chat', action: 'send' } },
  handler: async (context, { room, text }) => {
    context.server.to(room).except(context.client).emit('chat/message', { text });
    return { sent: true };
  },
});

const router = defineRouter({ chat: { send } }, { auth: { authorize } });
const server = new Server({ router, host: '127.0.0.1', port: 8000, protocol: 'http' });
await server.listen();

const client = await WrpcClient.connect('ws://127.0.0.1:8000/api');
await client.load('chat');
client.api.chat.on('message', ({ text }) => handleMessage(text));
await client.api.chat.send({ room: 'r1', text: 'hi' });
```

Inside Fastify:

```js
const { wrpcFastify } = require('@alexify/wrpc/fastify');

await fastify.register(wrpcFastify, { router, handshake: { preValidation: requireSession } });
fastify.wrpc.broadcast('system/announce', { text: 'maintenance in 5m' });
```

An upgrade is a request to `ws.path`, or `basePath` without it. The app's global hooks run on it, then
those of `handshake`, and one that throws refuses it with its status. `context.request` is the
FastifyRequest a call came with.

| Option of `procedure` | Meaning |
| --- | --- |
| `handler` | `(context, args, subscription) => result`, required |
| `access` | `'session'` by default, or `'public'` |
| `auth` | the procedure's level of the policy above |
| `input`, `output` | function or Standard Schema. Bad input is 400. `output` is checked only under `validation: { output: true }`, and a failure is 500 |
| `schema` | Fastify-shaped JSON Schema. Needs a `validatorCompiler` on some level (`validation: { ajv }` before 4.0) |
| `timeout` | ms, 408. Counts from `preValidation` to `onSend`, hooks and queue included |
| `queue` | `{ concurrency, size, timeout, before }`, 503 on overflow. Stands before `preHandler` by default |
| `meta` | free-form, read by hooks and introspection |
| `http` | maps a procedure to a REST route |
| `worker` | `true` or `{ group, exclusive }`: the handler runs in a thread group. `{ file, name }` in place of a `handler`. Needs `workers` on the server |
| `onRequest`, `preHandler` and the other phases | hooks of this procedure. `false` takes back the inherited ones |

**An option nobody reads is a `ConfigError`** since 4.0, at every level: `procedure({ hooks })`,
`procedure({ authorize })`, `cluster: { secrt }`.

`context` has `client`, `session`, `principal`, `server`, `signal`, `state`, `uuid`, `method`,
`procedure`, `request`, `http`, `join` and `watch`.

## Client

Without `transport` the URL picks a WebSocket (`ws:`) or plain HTTP (`http:`), which carries no feeds or
events. Everything else is a value from its subpath, so a page downloads what it uses:

```js
const { connect, ClientWsTransport } = require('@alexify/wrpc');
const { defineHooks } = require('@alexify/wrpc/hooks');
const { ClientSseTransport } = require('@alexify/wrpc/sse');
const { createTelemetry } = require('@alexify/wrpc/telemetry');

const client = await connect(url, {
  transport: [ClientWsTransport, ClientSseTransport], // tried in this order
  hooks: defineHooks({ onError: report }),
  telemetry: createTelemetry({ api }), // the @opentelemetry/api module
});
```

| 4.x | 5.0 |
| --- | --- |
| `transport: 'http'` | nothing for an `http:` URL, else `ClientHttpTransport` |
| `transport: ['ws', 'sse']` | `[ClientWsTransport, ClientSseTransport]` |
| `transport: 'worker'` | `ClientWorkerTransport` of `/worker` |
| `connect(url, { worker })` | the same with `transport: ClientEventTransport` of `/worker` |
| `WrpcClientProxy` of the main entry | of `/worker` |
| `hooks: { … }`, `telemetry: { api }` | `defineHooks({ … })`, `createTelemetry({ api })` |
| `authorize`, `principal`, `addHook()` | the same, on a client that has `hooks`: `defineHooks()` is enough |

The old forms throw a `ConfigError` that names the import, so one test run finds them. A server, a router
and `createWorkers` still take bare `hooks` and `telemetry`.

- **`WrpcClient.start(url, options)`** (5.1) answers a client at once and connects behind it, by the cycle
  of a reconnect. Use it where the server may be away: a page opened offline, a worker. `connect()`
  rejects there. Until `'open'` a call is a 503, or waits under `retry`.
- **`retry` covers feeds as well as calls** since 4.2: `{ attempts: Infinity }` opens a feed again after a
  503, from the last event id. Without it a refused feed is over. **It also sends a call again that was cut
  off in flight**, since that is a 503 as well: the handler runs twice. Give a write
  `{ retry: false }` (`client.api.orders.push(order, { retry: false })`), and the calls inside
  `authenticate` and `refresh` too.
- Listen to `'error'`. With no listener every failed attempt is printed, under `logger: false` too.
- One connection for a SharedWorker and its tabs: `js-local-first-sync`.

## Worker threads

Since 4.1, `@experimental`: the API may change in a minor, so pin `~5.1.0`. A procedure that computes says
`worker: { exclusive: true }`, and the server gets the groups:

```js
const { createWorkers } = require('@alexify/wrpc/worker');

const threads = createWorkers({ cpu: { file: require.resolve('./cpu.js'), size: 3 } });
const auth = { authorize };
const server = new Server({ router, workers: threads, auth, port: 8000, protocol: 'http' });
await threads.start(); // cpu.js: module.exports = serveWorker({ router })
await server.listen();
```

- The handler works on copies, `context.request` is `null`, and `client.join()` and `startSession()` answer a
  promise. `threads.pool('cpu').run('unit/name', args)` asks no right.
- A lost thread or a full queue is a 503 with `details.reason` `worker-*`. Close with
  `threads.close({ drain })`, after the server.
- A group with `listen` puts a server in every thread, and `reusePort: true` of `Server` shares a port (Linux,
  Node.js 22.12+).

The whole of it: `node-multithreading` for what computes, `node-scaling-highload` for servers in threads.

## Hooks

One lifecycle for every call, subscription and inbound event, on every carrier:

`onRequest`, access and `preAuthorize`, `onSubscribe`, `preParsing`, `preValidation`, input validation,
`authorize`, queue, `preHandler`, the handler, `preSerialization`, output check, serialization,
`onSend`, `onResponse`. A failure passes `onTimeout` (for a 408), `onError`, `onSend`, `onResponse`. A
cancelled call ends in `onRequestAbort` in place of `onResponse`.

- `onRequest` and `onSubscribe` get `(context, head, extra)`. **`head` holds no `args`**: a check that
  reads `head.args` compares with `undefined`. `extra.args` parses the payload of a caller nobody has
  checked yet, so put rules about data in `preValidation` or `preHandler`.
- `onSend` gets `(context, head, payload, extra)` with the written text, for errors too, and returns a
  replacement. Redact in `preSerialization`, which gets the result.
- `preSerialization` and `onSend` run for **every value** of a feed. The others run once.
- There is no `(context, next)` chain: a hook returns or throws. `WrpcClient` takes the same
  phases, through `defineHooks()`.
- Events of one connection wait for the hooks of the ones before them (`eventOrder`).

## Errors

Throw `new WrpcError(message, { code: 404, details })`. Its numeric `code` is the wire status, the
exception to `ALX_ERR_` string codes. Of any other error only a whole number from 400 to 599 counts:
a string code, gRPC's `14` or MongoDB's `11000` reaches the client as a bare 500. Map domain errors at
the procedure boundary (`node-websocket-realtime`). The library's own errors are classes with
`ALX_ERR_*` codes since 3.0: `ConfigError`, `ArgumentError`, `ClosedError`, `ProtocolError`, and since 4.1
`WorkerError`.

## Validation

Pass a metaschema `Schema` as `input` and `output`. wrpc reads `~standard`, so defaults and decoders
apply, and an unknown key is a 400:

```js
const signUp = procedure({ access: 'public', input: SignUp, handler: createAccount });
```

Checked over WebSocket on the shared fixtures of `js-contracts-schemas`: all 11 verdicts match
`SignUp.parse`. `schema` and `input`/`output` are mutually exclusive on one procedure.

## Sessions

```js
const login = procedure({
  access: 'public',
  handler: async (context, { user, password }) => {
    const { id, roles } = await verify(user, password);
    context.client.startSession(undefined, { id, roles }); // the principal of later calls
    return { ok: true };
  },
});
```

- Over WebSocket, `startSession` sets no cookie, since an open socket has no response. The session
  lives for that connection. Log in over HTTP, and the upgrade restores it from the cookie.
- `state` writes are fire-and-forget and only top-level keys persist: reassign a nested branch.
- `MemorySessionStore` is the default. Use a shared store past one process.
- A dropped connection does not delete a session. `finalizeSession`, `revoke` and store expiry do.
- `finalizeSession` ends the session of its own token: on every instance under `auth` with a
  backplane, on this one without `auth`.
- `revoke({ subject })` deletes the rows only where the store can: `createRedisSessionStore({ client,
  subjects: true })`. It answers `{ rows: null }` when they stayed, and their holders get in again.

## Gotchas

- `system/introspect` is **public by default** and lists every method and its input schema. Set
  `introspection: 'session'` or `false`, or `{ access: 'session', schemas: false }`.
- `timeout` answers the caller and aborts `context.signal`, and the handler runs on unless it watches
  it. A timed-out call keeps its `queue` slot until a started handler settles.
- Subscriptions take no `timeout` or `queue`.
- Reserved names in a unit: `on`, `hooks`, `emits`, `consumes`, `auth`, `validation`, `serializer`,
  `codec`, `validatorCompiler`, `serializerCompiler`. A unit may be **named** `auth`. A version key is
  `unit.vN`: `auth.1` and `auth.beta` are rejected.
- Never branch an access decision on `client.meta`: the client declares it.
- `client.join(room)` outlives the user on the connection. Join a user's room with `context.join`.
- `ws.verifyClient` is synchronous and admits with `true` alone. A promise is refused with 403.
- Rooms stay in one instance without a backplane. `createEventLog` is per-instance, and SSE channels need
  sticky routing between processes. Threads built with `host.shared` share rooms and sessions.
- `server.close({ drain })` waits for calls, never for subscriptions. Close the injected backplane
  after it.
- An event for a unit the client did not `load()` surfaces as `unhandled-event` on the client.
- Keep the default `generateId` where tabs share the connection of a worker: a stream goes to whoever is
  sent its id first, and a counter's `5` is in almost every packet.
- A stream's `write()` answers `false` past the mark, over a WebSocket too since 3.1: wait for
  `'drain'`. A handler may hold 256 open streams towards a client (`maxOutboundStreams`).

## Before production

Set `cors.origins`, a real session store, `SIGTERM` with `close({ drain })`, `instanceId` from the
orchestrator, a Pino logger, a decision on `introspection`, per-connection limits (`maxCalls` is 1000
by default) and sticky routing if SSE or event logs are used. Start the server once with the
production options: a refused one is a `ConfigError` there.

Related skills: `node-websocket-realtime`, `node-access-control`, `js-contracts-schemas`,
`node-multithreading`, `node-scaling-highload`
