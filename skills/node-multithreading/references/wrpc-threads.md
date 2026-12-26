# Worker threads of wrpc

Read this when a wrpc procedure computes, or when one process should serve wrpc from several threads.
`@alexify/wrpc/worker` (4.1+) runs groups of threads over `node:worker_threads`, with nothing to
install. The code and the answers below were checked on wrpc 4.1.0 and Piscina 5.4 over real sockets, on
Node.js 24. The cost of a call, `stallTimeout` of 10 s and what is said of uWebSockets.js are from its docs.

**It is `@experimental`: the API may change in a minor.** Pin `~4.1.0` and read the changelog before
moving. The rest of wrpc keeps semver.

## Which one

| You have | Use |
| --- | --- |
| Handlers that wait for a database or a service | Nothing. One event loop runs thousands of them |
| A few procedures that compute for more than a few ms | `worker: { exclusive: true }` and one group |
| CPU work outside wrpc: a plain route, a job | Piscina, see [worker-pool.md](worker-pool.md) |
| wrpc procedures that compute, and a Piscina already | `createPiscinaPool` over that instance |
| A core full of ordinary traffic | Replicas. On one big machine a group that listens (`node-scaling-highload`) |
| Work that must survive a restart | BullMQ. A thread that dies loses what it was doing |

## A procedure that computes, in Fastify

```js
// router.js: loaded by the app and by every thread
const { defineRouter, procedure } = require('@alexify/wrpc');

const build = async (context, { year }) => buildReport(year, context.principal.id);

const units = {
  reports: {
    build: procedure({
      input: ReportArgs, // a metaschema Schema
      timeout: 30_000,
      worker: { exclusive: true }, // it computes: a thread to itself
      auth: { authz: { resource: 'report', action: 'build' } },
      handler: build,
    }),
  },
};

module.exports = defineRouter(units);
```

```js
// cpu.js: what a thread of the group is
const { serveWorker } = require('@alexify/wrpc/worker');

module.exports = serveWorker({ router: require('./router.js') });
```

```js
// realtime.js
const fp = require('fastify-plugin');
const { wrpcFastify } = require('@alexify/wrpc/fastify');
const { createWorkers } = require('@alexify/wrpc/worker');

// A copy a thread can be sent. null stays null: { ...null } would be a caller
const authenticate = async (context, { principal }) => (principal === null ? null : { ...principal });

const realtime = async (fastify, { router, authorize, size }) => {
  const groups = { cpu: { file: require.resolve('./cpu.js'), size } };
  const threads = createWorkers(groups, { logger: fastify.log });
  fastify.addHook('onReady', async () => {
    await threads.start();
  });
  fastify.addHook('onClose', async () => {
    await threads.close({ drain: 5_000 });
  });
  const auth = { authenticate, authorize };
  await fastify.register(wrpcFastify, { router, workers: threads, auth, drain: 10_000 });
  fastify.decorate('threads', threads);
};

module.exports = fp(realtime, { name: 'realtime' });
```

- **Copy the principal under `auth`.** With no `authenticate` the principal is the live state of the
  session, a proxy. wrpc 4.1.0 cannot clone it, and every procedure with `worker` answers a bare 500
  (`context.principal cannot be cloned` in the log).
- **Keep the `null` check in that copy.** Without it a request with an unknown token passed the identity
  check as `{}`, where it must get 401.
- Only the handler leaves. The session, hooks, rights, validation, `queue`, `timeout` and serialization
  stay in the thread of the connection. Nothing changes for the client.
- Start in `onReady`: a group that lacks a procedure, or a file that does not load, then fails
  `listen()` and not the first call. Close in `onClose`: the `drain` of the plugin runs before it.
- In ES modules `file` is `new URL('./cpu.js', import.meta.url)`, and the group is the default export.
- Take `size` from the CPU the container gets (`node-config`). The default is the cores minus one.
- The router is loaded once more in **every** thread. Do not open a database at import: open it in the
  file of the group, and close it in `onStop` of `serveWorker({ router, onStop })`.
- With several groups each procedure names its own: `worker: { group: 'cpu', exclusive: true }`.

## Shared or exclusive

- `worker: true` shares a thread with up to 64 calls. It suits a handler that waits. One that computes
  holds up the others, and the thread logs `worker.blocked` with its name after 200 ms.
- `exclusive: true` waits for a thread with no other call. A subscription is refused with it, and a feed
  stands still while an exclusive call computes beside it: give feeds a group of their own.
- Sending a handler away costs about 10 µs. It pays only for work longer than that.

## What the handler finds

| In a thread | |
| --- | --- |
| `args`, `principal`, `meta`, `state`, `method` | Copies. A function in them fails the call with a 500 |
| `context.request` | `null`. There is no `fastify`, and no `fastify.db` |
| `context.server.clients` | Throws. The clients are the other thread's |
| `client.join()`, `client.ask()`, `startSession()`, `server.to(room).emit()` | A **promise**: `await` it |
| `session.state` | A copy. A top-level key you set reaches the session. Return `{ ...state }`, never `state`: it cannot be cloned, a 500 |
| `signal`, `log` | As ever. A loop that computes hears no signal |

`AsyncLocalStorage` does not cross. Return a large buffer with `transfer(value, [buffer])`: it is moved,
and the sender's copy is empty afterwards.

## Work that no client asked for

```js
const options = { exclusive: true, timeout: 30_000 };
const report = await threads.pool('cpu').run('reports/build', { year: 2026 }, options);
```

**`run()` checks the arguments and nothing else.** No session, hook, right or queue stands before it, and
it ignores the `timeout` and `worker` of the procedure. In a route, authorize first. `context.client`,
`context.session` and `context.principal` are `null` there.

## When a thread fails

| What happens | The caller gets | Then |
| --- | --- | --- |
| The thread dies | 503, `details.reason: 'worker-lost'` | Replaced: at once, then after 100 ms, doubling to 30 s |
| The queue is full, or the wait is over | 503, `worker-queue-full` or `worker-queue-timeout` | `queue: { size, timeout }` of the group, 1024 and 30 s |
| `timeout` passes, or the caller cancels | 408, or nothing | The thread stays. It is ended only if it answers no ping for `stallTimeout` (10 s) |
| No thread stays up | 503, `worker-unavailable` | `threads.healthy` is `false`: put it into readiness |

- **`worker-lost` is not retried for you**: the handler may have written something already. Turn on the
  client's `retry` only for calls that are idempotent.
- A long computation that somebody still waits for is left alone, however long it takes.
- `WorkerError` (`ALX_ERR_WORKER_START`) from `start()` holds in `cause` what the thread said.
- `threads.restart('cpu', { drain })` replaces the threads one by one.

## Over your Piscina

```js
const { Piscina } = require('piscina');
const { createPiscinaPool } = require('@alexify/wrpc/worker/piscina');

const piscina = new Piscina({ filename: ownTasks, minThreads: 4, maxThreads: 4, maxQueue: 1024 });
const file = require.resolve('./cpu.js');
const threads = createWorkers({ reports: createPiscinaPool({ piscina, file, links: 1 }) });

await threads.close(); // lets go of its threads
await piscina.close(); // and only then
```

- The instance stays yours: its size, queue and closing. Your own tasks run beside the procedures.
- `links` threads are held for subscriptions. With `links: 0` a router that has one fails `start()`.
- Set `minThreads`, or Piscina ends an idle thread and the next call loads the router again.
- A cancelled call keeps its thread here too, unlike a task of yours given a `signal`.

## Limits

- `rest: { lifecycle: 'fastify' }` refuses a procedure with `worker`.
- A server with such a procedure and no `workers` option does not start.
- A client reaches a service in a thread with `connect('worker://cpu', { transport: 'worker', workers })`.
  Nobody is trusted for being in the same process: pass its `headers`, or vouch for it with `session`. The
  `auth` you gave the app's server does not apply there: give it to `serveWorker` or to the router too.
- uWebSockets.js: a thread that dies with an open app ends the whole process.
