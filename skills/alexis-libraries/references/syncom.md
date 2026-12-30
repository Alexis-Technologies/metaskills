# @alexify/syncom

> **Not published.** `package.json` carries `0.0.1`, a development placeholder. There is no release
> and no tag, and the API may still change. Never advise installing it from npm, and never add it to
> a production dependency. `npm install @alexify/syncom` in its own docs describes a future release.

Local-first data engine: records on disk or in the browser, an operation log, and replication that
converges without coordination (registers, counters, sets, lists, text, trees). Node.js 24+, no runtime
dependencies. Uses `'use strict'`, as wrpc does. Read from its `main` on 2026-12-30.

## When to consider it

- Offline-first clients, collaborative documents, peer-to-peer sync, tamper-evident logs.

Until it is released, use it only for experiments, through a workspace link or git dependency, with
the maintainer's agreement. For production today, keep the server authoritative: REST or `wrpc` over
the native driver, with the concepts in `js-local-first-sync`.

## Shape of the API

```js
const { createDatabase } = require('@alexify/syncom/all');

const main = async () => {
  const storage = await createDatabase({ path: 'data' });
  const sid = await storage.insert({ name: 'Ada' });
  const record = await storage.document(sid);
  record.on('update', (data, delta) => handleChange(delta));
  record.name = 'Ada Lovelace';
  await record.save();
  await storage.inc(sid, 'hits', 1);
  await storage.validate({ last: 10 }); // the hash chain
};
```

- **`/all` registers every plugin. The core has none**: there `validate()` rejects with `ALX_ERR_NO_CHAIN`
  and `db.sync` throws `ALX_ERR_PLUGIN_MISSING`. A browser client takes the core with
  `plugins: [schema, query, sync]`, and a server adds `host` (`/host`), which holds `db.sync.unit()`.
- Storage engines: files, OPFS (`/fs`), IndexedDB (`/idb`), SQLite (`/sqlite`), MongoDB (`/mongodb`), memory.
  **In a browser the core has no default engine** and throws without one. `/all` opens OPFS.
- Schemas: a metaschema model, or any Standard Schema, validates writes.
- A record's id is its `sid`. `db.insert()` answers it, `db.Task.insert()` answers a document that has it.
- Match errors on `code`: `ALX_ERR_*`, listed in `docs/reference/api.md`. A refusal of a host keeps the
  numeric code of the wire and names the check in `error.details.check`.

## Replication over wrpc

wrpc is injected: `createWrpcLink(client)` of `/wrpc` takes a `WrpcClient` you make. It needs wrpc 5.0 on
both ends, and 5.1 for one connection shared with tabs.

```js
const scope = (sid, data) => data.board ?? '*'; // whose record it is, the same on every node

const db = await createDatabase({ path: 'server', schema, sync: { scope } });
const unit = db.sync.unit({
  scopes: (principal) => principal.boards, // what the user may read and write
  authorizeWrite: ({ op }) => op.type !== 'delete', // also peer.principal, current, after
});
const router = defineRouter({ syncom: { ...unit, auth: { authorize: false } } }, { auth });
```

- **Who calls is the `auth` policy of wrpc**, and a call without a session is a 401. What the user may have
  is `scopes`: a list, `['*']` for everything, `[]` for the global records alone. An answer that is no list
  is a 403. It is asked at hello, at least every `revalidate` (60 s), and at once after
  `server.rpc.recheck({ subject })`.
- `scopes` is required once the database has `sync.scope`. Without `sync.scope` every signed-in user has
  every record. `unit({ authorize })` is gone, and an unknown option throws.
- Without the `auth` override a fail-closed policy refuses every node with 403.
- A node belongs to the first user who greets as it (`nodes: 'bind'`). It pushes its own ops only, and an
  `actor` in them has to be the user's `id`. `'prove'` asks for the key of the node instead.
- A refused op is undone on every node that had it, and its writer gets `ALX_ERR_WRITE_REFUSED`.
- `db.sync.revoke(node, scopes)` takes access from one device until `unrevoke()`: a lost phone. The node
  forgets the records once it hears of it.
- One connection carries one node. A second one is refused with 409 `CONNECTION_TAKEN`.
- Several units on one server: give each database a unit name of its own (`createWrpcLink(client, { unit })`).

Opening offline, several tabs and a SharedWorker: `js-local-first-sync`.

## Known limits

- A counter that one node increments before and after another node's concurrent `set()` of the record may
  read differently on different nodes.
- Encrypted records stay local.
- A nested object is one register: two nodes that change different keys keep one of the objects.
- The wire `PROTOCOL` stays 1 until the first publication, so checkouts of different dates can refuse each
  other. Deploy the host and the clients from one commit.

Related skills: `js-local-first-sync`, `node-websocket-realtime`
