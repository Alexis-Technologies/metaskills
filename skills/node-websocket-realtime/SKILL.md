---
name: node-websocket-realtime
description: WebSocket and realtime on @alexify/wrpc with upgrade auth, rooms, feeds, reconnect, drain. Use for chat, live data, dropped or leaking sockets
---

# WebSocket and Real-Time Systems in Node.js

Treat every WebSocket as a long-lived, stateful, untrusted resource: authenticate before the `101`
response, authorize every procedure, detect dead peers, respect backpressure, release everything on
close, keep domain code transport-agnostic, and design reconnection and scale-out from day one.

## Decision guide

| Need | Use |
| --- | --- |
| Realtime in an Alexis app | `@alexify/wrpc` with `wrpcFastify` on the app's Fastify server |
| Public or CRUD API | REST stays. wrpc is for realtime |
| Realtime with no Fastify | wrpc `Server`, or `createWrpc` from `/express` on a bare `http.Server` |
| Presence, cursors, typing | Room events (at-most-once) |
| A feed the client must not miss | Subscription with `tracked` and `createEventLog`, or `brokerFeed` |
| Push through a proxy that blocks WebSocket | SSE next: `transport: [ClientWsTransport, ClientSseTransport]` |
| One connection for every tab | `WrpcClientProxy` in a SharedWorker (`js-local-first-sync`) |
| Node.js as a client | `WrpcClient`. Global `WebSocket` (Node 22+) for a non-wrpc peer |
| Browser-to-browser data | WebRTC data channel (`@alexify/wrpc/webrtc`), server for signaling |
| A peer that speaks plain WebSocket | `ws` with `noServer: true`, see `references/server-patterns.md` |
| Existing Socket.IO code | Keep it and apply the rules |
| Framing bugs, a protocol library | `references/rfc6455.md` |

|  | Library `@alexify/*` | App (`auth8`) |
| --- | --- | --- |
| Host | Transport injected, no framework import | `wrpcFastify`, shares hooks, Pino, shutdown |
| Config | Constructor options | `node-config`: origins, limits, Redis URL |
| Sessions | Store injected | Redis through `createRedisSessionStore` |
| Tests | `node:test` with a real `WrpcClient` | Vitest with DI fakes, k6 or autocannon for load |

Default positions and why:

- Business logic, the database and serialization take most server CPU, not the WebSocket library.
  Do not choose by echo benchmarks: measure memory, CPU and `performance.eventLoopUtilization()`.
- Do not write protocol code in product projects: framing belongs in a tested library. wrpc has its
  own RFC 6455 engine and no dependencies.
- JSON is the default. `protoarrayCodec()` from `@alexify/wrpc/protoarray` on both ends shortens the
  packets. Measure first.
- Business logic must not know which transport delivered a call. A wrpc procedure already runs the
  same over WebSocket, HTTP and SSE. Keep `context` in the Presentation layer and pass plain values
  to the Application layer.

## Rules

### Connection setup and authentication

- Serve HTTP and WebSocket on one port. Under `wrpcFastify` the upgrade is a request to one route
  (`ws.path`, or `basePath`): the app's global hooks run on it, and other paths are refused.
- **Set `cors.origins`.** Without it the upgrade accepts any origin, and browsers do not apply the
  same-origin policy to WebSocket (Cross-Site WebSocket Hijacking). `Origin` is not authentication:
  a request with no `Origin` passes, since non-browser clients may omit or forge it.
- **Authenticate before the `101`** when anonymous sockets have no purpose, in a `handshake` hook
  (pattern below): `401` for no session, `503` when the store fails. `ws.verifyClient` is synchronous
  and **replaces** the default Origin gate.
- A connection that must reach a public `auth/signIn` stays open but can call only `public`
  procedures. Give it a deadline to authenticate.
- Browsers cannot set headers on `new WebSocket()`. Use an `HttpOnly`, `SameSite` session cookie, set
  by a login **over HTTP**: `startSession` over a socket sets no cookie and dies with the connection.
  With a bearer token use `bearerTransport()` and `bearerAuth()` from `@alexify/wrpc/auth`. Never put
  a long-lived token in the URL, because proxies log it.
- Tokens are opaque and revocable on the server. Under `auth` and a backplane a logout ends its
  token on every instance, and `revoke({ subject })` ends all sessions of a user. Without `auth` a
  logout stays on its instance.
- Lower the limits for untrusted connections: `ws.maxBuffer` (100 MiB by default, far too high),
  `maxCalls` (1000), `maxSubscriptions` (256), `maxBatch` (128), a per-procedure `queue` and
  `timeout`, and a rate-limit hook on `onRequest`.
- Leave `perMessageDeflate` off unless measured. Set `introspection: 'session'` or `false`: by
  default anyone can list every method.

### Authorization

- wrpc has two access values. `'public'` runs for anyone. `'session'`, the default, **admits every
  signed-in user**. Any other value throws at build.
- Per-resource authorization is `@alexify/kerberos` in the `auth` policy: `authorize` gets the
  validated args and allows only with `true`, so a procedure that declares no `authz` is refused.
- Under `auth` identity is checked on every call (`401`), then the right (`403`). Feeds and
  `context.join` rooms are asked again every `revalidate` (60 s). Call `recheck({ subject })` when a
  role changes. A right checked in a hook is asked once.
- Never branch an access decision on `client.meta`: the client declares it.

### Protocol and validation

- wrpc owns the envelope (`call`, `callback`, `event`, `subscribe`, `data`, `end`, `ping`). Packet
  shapes are in `references/wrpc-patterns.md`.
- Validate with `@alexify/metaschema`: a `Schema` is a Standard Schema and goes straight into `input`
  and `output`. Bad input answers `400` with `error.details.issues`. `output` is checked only under
  `validation: { output: true }`. See `js-contracts-schemas`.
- Throw `new WrpcError(message, { code: 404 })`: a **numeric** `code` is the wire status, the exception
  to `ALX_ERR_` codes. A domain error with `code: 'ALX_ERR_FORBIDDEN'` reaches the client as `500`. Map
  domain codes at the procedure boundary (`error-handling`).
- A 5xx message is replaced with the status text. Never set `expose` on an internal error.
- Give each call a `timeout`. It answers `408` and aborts `context.signal`, which the handler must
  watch: nothing else stops it.
- Render received text with `textContent`, never `innerHTML`.

### Heartbeat and dead peers

- A TCP connection can die silently (NAT timeout, sleeping laptop, mobile handover). The wrpc engine
  runs one timer for all connections (`ws.pingInterval`, 10 s) and terminates a peer that missed a
  pong. Never add a `setInterval` per connection.
- Browsers cannot send ping frames, so the client sends an application ping
  (`heartbeat: { interval: 30000, timeout: 10000 }` by default) and reconnects on a miss.
- Keep the interval below every proxy and load balancer idle timeout on the path (commonly 60 s).

### Reconnection (client)

- `WrpcClient` reconnects with capped exponential backoff and full jitter, which breaks up the
  thundering herd after a deploy. The attempt counter resets only after `reconnect.stableAfter`.
- After reconnect, in this order: session (cookie, bearer header or the `authenticate` hook), then
  subscriptions from the last event id, then units. The `authenticate` hook runs before the restore.
- **Rooms are not restored.** A reconnect is a new server-side client. Call the `join` procedure again
  on `'reconnect'`, so the right is asked again. A re-join in `onConnect` asks none.
- Never replay calls that were already sent: the server may have executed them. wrpc rejects them.
- A feed refused with a `503` is over, unless the client has `retry: { attempts: Infinity }`. **That also
  sends calls again, the ones cut off in flight included**: a write takes `{ retry: false }` or an
  operation id the server deduplicates.
- `connect()` rejects while the server is away. `WrpcClient.start(url, options)` keeps dialing.
- wrpc keeps no offline queue. Queue offline calls in a bounded outbox with an expiry per entry, see
  `js-local-first-sync`.

### Rooms and broadcasting

- Use `context.join(room)` and `server.to(room).except(client).emit('unit/name', data)`. The room is
  left on disconnect, and under `auth` when the user's session or right ends. `client.join` outlives
  both. A broadcast is serialized once.
- `to()` with an empty list reaches nobody. `emit()` returns the **local** recipient count.
- One user has many tabs and devices. Address a user through a room such as `user:<id>`, never a
  `Map<userId, socket>`.
- Room events are at-most-once. For anything a client must not miss, use a subscription with an event
  log, and send a snapshot when `log.since()` answers `null`.
- Debounce noisy broadcasts (presence, cursors, typing). Prefer single-room emits: a multi-room emit
  uses the broadcast channel.

### Backpressure

- `socket.send()` never blocks, and unsent data accumulates in memory. A subscription generator is
  paced by the transport: the pump waits for drain before pulling the next value.
- `createEventStream({ signal, highWaterMark })` bounds a push source and drops the **oldest** value.
  Read `stream.dropped` if the client must know it fell behind.
- `ws.maxBackpressure` (default `maxBuffer`) is the cap for one slow consumer. Past it wrpc
  **terminates** the socket with no close frame, so the client sees `1006` and reconnects. Set it.
- For bulk data use binary streams and honour `write()` and `'drain'`.

### Lifecycle, close codes, shutdown

Close codes are for connection-level failures. Per-call errors (validation, auth, rate limit) travel
inside messages as numeric codes.

| Code | Use | In wrpc |
| --- | --- | --- |
| 1000 | Normal close | `client.close()` on the client |
| 1001 | Going away | `server.close()`, `fastify.close()`, `client.close()` on the server |
| 1002 | Protocol error | Engine, on a bad frame |
| 1003 | Unsupported data | Own `ws` servers |
| 1006 | Abnormal, no close frame. Never sent | Seen after `terminate()` |
| 1007 | Invalid payload (bad UTF-8) | Engine |
| 1008 | Policy violation | Sealed-session refusal, own `ws` servers |
| 1009 | Message too big | Engine, over `maxBuffer` or `maxPayload` |
| 1011 | Internal error | Engine |
| 1012 | Service restart | Own `ws` servers. wrpc drains with 1001 |
| 1013 | Try again later (overload) | `acceptRpc: false`, own `ws` servers |
| 3000-4999 | Application-defined | Yours |

- Browser and Node clients may call `close()` only with `1000` or `3000-4999`.
- A client that sees `1009` will fail the same way on retry: send less.
- Graceful shutdown: `await server.close({ drain: 10000 })`, or the `drain` option of `wrpcFastify`
  and `fastify.close()`. Intake stops, new calls answer `503`, calls in flight finish, peers get
  `1001`, the rest is torn down. Subscriptions are **not** waited for. Close an injected backplane
  after it. Sequence and timeouts are in `node-graceful-shutdown`.
- Each socket is a file descriptor. Leaked sockets exhaust `ulimit -n`, then nothing connects.

### Scaling

- One process holds tens of thousands of idle connections. The real limit is the work per message. A
  procedure that computes says `worker: { exclusive: true }` (wrpc 4.1, `node-multithreading`).
- A WebSocket is pinned to its process. Scaling out raises three problems: fan-out (a **backplane**,
  `createRedisAdapter`), reconnects to another node (a shared session store), and state locality
  (route all users of one document to the node that owns it).
- With a backplane and a shared store, WebSocket needs **no** sticky routing. SSE channels do, between
  processes. An event log is per-instance: another instance answers `since() === null`, so send a snapshot.
- The backplane is a trust peer. Isolate and ACL it, and set `cluster: { secret }`.
- Proxies must forward `Upgrade` and `Connection` (nginx: `proxy_http_version 1.1`,
  `proxy_set_header Upgrade $http_upgrade`, `proxy_set_header Connection "upgrade"`).
- Set `instanceId` from the orchestrator, with no `.` in it.

### Collaborative design

The server orders operations, clients apply changes optimistically and rebase. Sync only source
data, give late joiners a snapshot plus the tail, show conflicts to users. See `js-local-first-sync`.

## Patterns

The full service, run over real sockets, is in `references/wrpc-patterns.md`.

### Fail-closed authorization with Kerberos

```js
const authorize = async (context, principal, authz, args) => {
  if (context.method === 'system/introspect') return true; // or load() gets 403
  if (authz?.resource !== 'room' || !authz.action) return false; // no rule, no access
  const { id, roles } = principal; // the session's state: startSession(undefined, { id, roles })
  if (roles.length === 0) return false; // Kerberos throws on an empty list: a 503, not a 403
  const attr = { members: await rooms.members(args.room) };
  const resource = { id: args.room, kind: 'room', attr };
  return kerberos.isAllowed({ principal: { id, roles }, resource, action: authz.action });
};

const send = procedure({
  input: SendMessage, // a metaschema Schema
  timeout: 5000,
  auth: { authz: { action: 'send' } },
  handler: withDomainErrors(sendMessage),
});

const router = defineRouter({ chat: { auth: { authz: { resource: 'room' } }, send } });
```

A procedure any session may call says `auth: { authorize: false }`. Mount a syncom unit the same way,
`{ ...unit, auth: { authorize: false } }`, or every node is refused: its own `scopes` decide.

### Session check before the `101`

```js
const requireSession = async ({ headers, url }) => {
  const token = fastify.wrpc.sessions.transport.read({ headers, url });
  const state = token ? await readSession(token) : null; // throws a 503 when the store fails
  if (!state) throw new WrpcError('Unauthorized', { code: 401, statusCode: 401 });
};

const handshake = { preValidation: requireSession };
const auth = { authorize, revalidate: 30000 };
await fastify.register(wrpcFastify, { router, auth, handshake, cors, sessions, ws, drain: 10000 });
```

### A feed that resumes

```js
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
```

The publisher does `const id = log.push(message)`, then `bus.emit(room, tracked(id, message))`.

### Client

```js
const reconnect = { minDelay: 500, maxDelay: 30000, factor: 2, jitter: true };
const retry = { attempts: Infinity }; // for the feed. A write says { retry: false }
const client = await WrpcClient.connect('wss://app.example/api', { reconnect, retry });
await client.load('chat');
client.api.chat.on('message', render); // listeners survive a reconnect
const feed = client.api.chat.feed.subscribe({ room }, { onData: render, onError: showError });
```

Call through `client.api` each time: units are rebuilt on reconnect. Since 5.0 transports are classes,
and `hooks` and `telemetry` come from their subpaths (`alexis-libraries`).

## Anti-patterns

- A procedure guarded only by `access: 'session'`: every signed-in user can call it.
- A right checked in a hook, or a user's room joined with `client.join`: neither ends with the right.
- A custom `ws.verifyClient` that forgets Origin, since it replaces the default gate.
- No `cors.origins` in production. Tokens in query strings. `Origin` trusted as authentication.
- A domain error with a string `code` thrown through wrpc: the client gets `500`.
- A `setInterval` per connection. Socket handlers whose closures capture large buffers.
- `Map<userId, socket>` (the second tab replaces the first). Iterating all clients for room messages.
- Assuming rooms survive a reconnect, or that room events are delivered exactly once.
- Replaying writes after a reconnect, `retry` included. No event id, so offline events are lost.
- Importing `ws` or wrpc in Domain or Application code. Business logic calling `socket.send`.
- Hand-written framing in an application.
- A proxy idle timeout shorter than the heartbeat. `MemorySessionStore` across instances.

## Checklist

- [ ] HTTP and WebSocket share a port. Unknown upgrade paths get a status.
- [ ] `cors.origins` is set. Session is checked before the `101`, or the socket is public-only.
- [ ] Every non-public procedure has an `authz`, and `auth.authorize` fails closed.
- [ ] `input` is a metaschema `Schema`. Domain errors map to numeric codes.
- [ ] `maxBuffer`, `maxBackpressure`, `maxCalls`, a rate limit and `introspection` are set.
- [ ] Rooms are re-joined on `'reconnect'`. Feeds use `tracked` and handle `since() === null`.
- [ ] Calls that write are not replayed, or carry ids.
- [ ] Shutdown uses `drain`. The backplane closes after it.
- [ ] Multi-node: backplane, shared session store, `instanceId`, proxy forwards `Upgrade`, idle
      timeouts exceed the heartbeat.
- [ ] Domain code depends on plain values, not on wrpc or `ws`.

Related skills: `js-local-first-sync`, `alexis-libraries`, `js-contracts-schemas`, `error-handling`,
`node-access-control`, `node-http-server`, `node-scaling-highload`, `node-crypto-auth`,
`node-security`, `node-graceful-shutdown`, `node-streams`
