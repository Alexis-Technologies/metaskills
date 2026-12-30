# syncom client: offline, tabs and a shared connection

Read this when wiring `@alexify/syncom` into a client. It is 0.0.1 and unpublished: use a workspace
link or a git dependency, with the maintainer's agreement, and never the registry. The code ran on
Node.js 24 against its `main` of 2026-12-30 and wrpc 5.1.0. `fake-indexeddb` stood in for a browser.

## Opening offline

`WrpcClient.connect()` rejects when the server is away, and syncom then holds the node with no link:
nothing dials it again but `db.sync.sync()` or the next open. `WrpcClient.start()` (wrpc 5.1) answers a
client at once and connects when it can. With `retry` the first hello waits for the server, and the
writes made meanwhile follow it:

```js
const connect = (node) => {
  const reconnect = { minDelay: 500, maxDelay: 30000 };
  const options = { reconnect, retry: { attempts: Infinity }, authenticate: signIn };
  const client = WrpcClient.start(node.url, options);
  client.on('error', logOnce); // with no listener every failed attempt is printed
  return createWrpcLink(client);
};
```

- **Both parts are needed.** Without `retry` the first hello is refused with a 503, and a feed that a
  server refuses for a while is over.
- `retry` holds for every call of the client, so the calls inside `signIn` say `{ retry: false }`:
  `client.call('auth/signIn', credentials, { retry: false })`. syncom keeps its own pushes out of it.
- **`peers()[0].connected` is `true` before there is a connection.** For an indicator read `subscribed`,
  and `lastError` for the reason. `awaitDocumentPushed(sid)` says that a write is on the server.
- `awaitInitialReplication()` lasts as long as the outage. Never await it before the UI shows.
- Register the server when the app first starts, before it writes: the ops of a database with no node are
  kept only within the log's retention (about 10 000), and dropped ones never reach a server added later.
- A numeric `401` in the `error` event of `db.sync` means that nobody is signed in on the link. The node
  keeps its writes. Sign in on the client, then call `db.sync.sync(url)`.

## One client for syncom and the app

`createWrpcLink(client)` closes the client with the link. For a client the app calls its own procedures
through, pass `keepOpen` and close it yourself, after the database:

```js
const client = WrpcClient.start(url, { retry: { attempts: Infinity } });
const sync = { connect: () => createWrpcLink(client, { keepOpen: true }) };
const db = await createDatabase({ path: 'board', schema, engine, sync });
```

A connection carries one node. A second database over the same client is refused with 409
`CONNECTION_TAKEN`: give it a client of its own. Under this `retry` the app's own calls that write take
`{ retry: false }`: one cut off in flight is sent again, and runs twice.

## A SharedWorker that syncs for every tab

One database leads in the worker, writes and replicates. Every tab reads IndexedDB itself, sends its
writes to the worker, and calls the server over the worker's connection. The server sees one client.

```js
// shared-worker.js
import { WrpcClient } from '@alexify/wrpc';
import { WrpcClientProxy } from '@alexify/wrpc/worker';
import { createRouterHost, defineRouter } from '@alexify/wrpc/worker/router';
import { createDatabase } from '@alexify/syncom/all';
import { idbEngine } from '@alexify/syncom/idb';
import { openShared, PROCEDURES } from '@alexify/syncom/shared';
import { createWrpcLink } from '@alexify/syncom/wrpc';

import { reportError, schema, url } from './app.js';

const client = WrpcClient.start(url, { retry: { attempts: Infinity } });
client.on('error', reportError);

const openBoard = async () => {
  const engine = idbEngine({ name: 'board' });
  const election = { locks: navigator.locks }; // a newer worker waits until the old one lets go
  const sync = { connect: () => createWrpcLink(client, { keepOpen: true }) };
  const options = { createDatabase, engine, path: 'board', schema, election, sync };
  const board = await openShared(options);
  await board.waitForLeadership();
  if (board.sync.listNodes().length === 0) await board.sync.addNode({ url });
  return board.serve(); // the writers of the leader, by name
};

const opening = openBoard();
opening.catch(reportError);
const writers = {};
for (const name of PROCEDURES) {
  const handler = async (context, call) => (await opening)[name].handler(context, call);
  writers[name] = { handler };
}
const router = createRouterHost(defineRouter({ 'syncom-db': writers }), { trust: 'port' });
// No await above this line: a tab that connects while nobody listens is not heard
const proxy = new WrpcClientProxy({ client, router });
```

```js
// tab.js
import { connect } from '@alexify/wrpc';
import { ClientEventTransport } from '@alexify/wrpc/worker';
import { createDatabase } from '@alexify/syncom/all';
import { idbEngine } from '@alexify/syncom/idb';
import { openShared } from '@alexify/syncom/shared';
import { createSharedChannel } from '@alexify/syncom/wrpc';

import { schema } from './app.js';

export const openTab = async (worker) => {
  const page = await connect('worker://board', { transport: ClientEventTransport, worker });
  const board = await openShared({
    createDatabase,
    engine: idbEngine({ name: 'board' }), // a tab reads IndexedDB itself
    path: 'board',
    schema,
    election: { follower: true }, // the worker leads
    channel: () => createSharedChannel(page, { keepOpen: true }), // writes go to the worker
  });
  return { board, page };
};
```

- Write through `board.collection('Task').insert(data)`, which answers the `sid`. `page.load('chat')`
  gives the procedures of the server.
- `keepOpen` is on both ends: without it a write past its timeout closes the client that every other call
  of the tab goes through.
- `trust: 'port'` lets every page of this origin call the writers. It says nothing of the user.
- Keep the default `generateId` of the server. The worker finds whose a stream is by its id, so a counter
  sends it to the wrong tab.
- `/worker/router` is `@experimental` in wrpc and adds about 47 KB to the worker. A channel over a plain
  `MessagePort` needs neither it nor wrpc (`docs/guide/storage-shared-worker.md` of syncom).
- In a tab `modify()`, a write by query and `sync` are refused with `ALX_ERR_NOT_LEADER`: a function does not
  cross a port. `transact()` works there, without `insert()` and without reading its own writes.
