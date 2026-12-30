---
name: alexis-libraries
description: Pick and use @alexify kerberos, wrpc, migronaut, metaschema, protoarray, syncom, mailer. Use when choosing or calling one of them
---

<!-- Rewritten from the Metarhia libraries cheat sheet as a decision guide for the @alexify packages.
     Every API and gotcha here was read from the package source or run against it. -->

# Alexis libraries

Choose an `@alexify/*` package by the problem, call only what its installed version exports, and
know where it stops. Each library has one reference with its API and verified gotchas. Read it before
writing code against the library:

[kerberos](references/kerberos.md), [wrpc](references/wrpc.md),
[migronaut](references/migronaut.md), [metaschema](references/metaschema.md),
[protoarray](references/protoarray.md), [syncom](references/syncom.md),
[mailer](references/mailer.md).

For metautil data structures use the `metautil-data-structures` skill. How one schema reaches every
consumer is the Validation chain of `js-contracts-schemas`.

## Versions and status

Read from each repository on 2026-12-30 (`package.json`, git tags, `CHANGELOG.md`). The released
versions match npm on that date. Before pinning, run `pnpm view <package> version`, and read
`node_modules/<package>/package.json` before trusting an API detail.

| Package | Version | Node.js | Status | Role |
| --- | --- | --- | --- | --- |
| `@alexify/kerberos` | 5.0.0 | 18+ | released | authorization policies |
| `@alexify/wrpc` | 5.1.0 | **22+** | released, threads and `/worker/router` experimental | realtime RPC |
| `@alexify/migronaut` | 3.0.0 | **22.18+** | released | MongoDB migrations |
| `@alexify/metaschema` | 4.0.0 | 18+ | released | single source of schemas |
| `@alexify/protoarray` | 3.1.0 | 18+ | released | positional JSON serialization |
| `@alexify/mailer` | 1.2.1 | **22+** | released, email only | email and its reliability layer |
| `@alexify/mailer` | 2.0 | **22+** | **unreleased**, branch `feature/messenger` | twelve more channels |
| `@alexify/syncom` | 0.0.1 | **24+** | **not published** | local-first sync engine |
| `@alexify/messenger` | 0.0.1 | **22+** | **not published** | none: its channels go into mailer 2.0, and the repository will be archived |

All are CommonJS with handwritten `.d.ts` and zero runtime dependencies. Hosts (Fastify, Redis, the
MongoDB driver, BullMQ) are injected by the application and checked by shape. A library declares a
peer only for a package it requires lazily or takes from the caller, never at load time, and marks
it optional when most consumers never use it: migronaut requires `mongodb` on first use and takes
`mongoose` as an optional peer, and syncom's editor packages are optional peers the caller injects.

## Decision guide

| Need | Use | Not when |
| --- | --- | --- |
| Validate input, derive types and API docs | `metaschema` | never hand-write a second schema |
| MongoDB validator, indexes, document mapping | `metaschema/mongodb` | it does no I/O: the DAL calls the driver |
| Roles, ownership, tenancy, list filters | `kerberos` | authentication, rate limits |
| Bidirectional calls, subscriptions, rooms, streams | `wrpc` | public or CRUD API: REST stays |
| A wrpc procedure that computes | `worker: { exclusive: true }` of `wrpc/worker` | the handler waits for I/O: no thread |
| One-time data change, in order, with rollback | `migronaut` migration | indexes only: declared collection |
| Rewrite documents to a new shape `v` | `migronaut` background migration, or a BullMQ job | lazy migration on read |
| Current indexes and validators of a collection | `migronaut converge` | experimental: review the plan |
| Fewer bytes for repeated records on a shared schema | `protoarray` | public APIs, low-volume endpoints |
| Fewer bytes on a wrpc connection | `protoarrayCodec()` of `wrpc/protoarray` | before measuring the traffic |
| Transactional email with retries and delivery events | `mailer` 1.x | SMS, chat, push: not released |
| SMS, chat apps, push | nothing yet: `mailer` 2.0 is unreleased | `@alexify/messenger`: never published |
| Email that must go out when a write commits | `mailer/mongodb` outbox | no replica set |
| Offline-first, CRDT sync | `syncom`, **experiments only** | anything shipping today |

### Replacing Metarhia packages

| Metarhia | Alexis |
| --- | --- |
| metacom | `@alexify/wrpc` |
| metaschema | `@alexify/metaschema` (a major rewrite: see its reference) |
| metasql | native driver, own DAL, `@alexify/metaschema/mongodb`, `@alexify/migronaut` |
| metalog | Pino |
| Impress, metavm | Fastify, autoload, `fastify-plugin` |
| Hand-written ACL or RBAC | `@alexify/kerberos` |
| globalstorage | `@alexify/syncom`, once it is published |
| metautil helpers | native APIs, or `metautil-data-structures` for its ADTs |
| metaconfiguration | `node-config`: one schema, loaded once |
| metatests | `node:test` in libraries, Vitest in apps |

## Rules

- Target the current major. A consumer on an older major gets the older behaviour, and a caret range
  never crosses a major.
- Validate at the boundary with metaschema, authorize with Kerberos, then run domain code. Keep that
  order on every transport. A right that needs no args may be asked before parsing.
- Never advise installing `@alexify/syncom`, `@alexify/messenger` or an unreleased mailer 2.0.
- Inject hosts and drivers. Do not add a runtime dependency to a library to reach one.
- Match errors on `code`, never on the message text.
- Release what a kit opens: `migrator.disconnect()`, `server.close({ drain })`, `worker.close()`.

## kerberos

Choose it when a decision depends on roles, ownership, tenancy or attributes, and when a list must
show only what the caller may see.

```js
const { Kerberos } = require('@alexify/kerberos');
const { planner } = require('@alexify/kerberos/planning');

const kerberos = new Kerberos(policies, derivedRoles, { onError: 'deny', planner });
const isAllowed = await kerberos.isAllowed({ principal, resource, action: 'delete' });
const plan = await kerberos.planResources({ principal, resource: { kind: 'expense' }, action });
```

- **Target 5.x.** Below 4.0 a `DENY` on a partial wildcard does not deny. Running it, `view:*` still
  allowed `view:secret` on 1.0.0 (`alioth-api`) and on **2.0.1 (`auth8`)**. On those consumers list
  actions in deny rules until the pin moves. 4.3.0 denies it, and still skips a misspelled `DENY` rule
  and takes an `async` condition for a yes. 5.0 refuses both. The upgrade changes semantics.
- The planner, the cache, the `$expr` codec, the logger and telemetry are subpaths since 5.0, passed as
  options: `createLogger(pino())`, `createPolicyCache(store, { codec })`. A raw value is refused.
- `onError` defaults to `'throw'`. Set `'deny'`. Malformed arguments throw either way: a principal needs
  at least one role, and the resource of a check an `id`.
- A function condition is `opaque` in a plan. Use `$expr` conditions for anything a list filter needs.
- A plan inlines principal data. Keep it on the server.

## wrpc

Choose it for realtime next to REST, mounted in Fastify through `@alexify/wrpc/fastify`. Target 5.x: the
wire is that of 4.x, so the two ends move in any order, and a server needs no change.

```js
const { defineRouter, procedure } = require('@alexify/wrpc');

const rule = { authz: { resource: 'chat', action: 'send' } };
const send = procedure({ input: SendMessage, auth: rule, handler: sendMessage });
const router = defineRouter({ chat: { send } }, { auth: { authorize } });
```

- **`access` is only a session gate.** A procedure without `access` defaults to `'session'`: anonymous
  callers are refused and **every signed-in user is admitted**, whatever their role. Any other value
  throws when the procedure is built.
- **So Kerberos runs in the `auth` policy.** `authorize` gets the validated args and allows only with
  `true`: return `false` for a procedure with no `authz`. It is asked again while a feed or a room of
  the call lasts, which a hook is not. The function is in `references/kerberos.md`.
- Start sessions with `{ id, roles }` at the top of the state: that is `context.principal`, and `id` is
  what `revoke({ subject })` and `recheck({ subject })` name.
- `system/introspect` is public by default and lists every method. Set `introspection`.
- `timeout` answers the caller and aborts `context.signal`. The handler runs on unless it watches it.
- `output` is checked only under `validation: { output: true }`.
- A login over WebSocket sets no cookie. Log in over HTTP.
- `MemorySessionStore` is the default: replace it past one process.
- An option nobody reads is a `ConfigError` since 4.0: start the server once before a deploy.
- **A client takes what it uses as a value** since 5.0, from the subpath that holds it: a transport class
  (`ClientSseTransport` of `/sse`), `defineHooks()` of `/hooks`, `createTelemetry()` of `/telemetry`. A name
  (`'sse'`) or a bare object is a `ConfigError` that says what to import.
- `WrpcClient.connect()` rejects while the server is down. `WrpcClient.start()` (5.1) answers a client at
  once and connects behind it.

## migronaut

Choose a migration for a change with a history, and a declared collection for an end state.

```js
const { MigratorKit } = require('@alexify/migronaut');

const migrator = new MigratorKit({ uri, dbName, migrationsDir: './migrations' });
await migrator.connect();
try {
  await migrator.up();
} finally {
  await migrator.disconnect();
}
```

- `up` and `down` are both required in a migration file, and a mistyped export (`useTransactions`) is
  refused since 3.0.
- Codes are `ALX_ERR_*` since 3.0. Stop a run before `disconnect()`, which rejects under it.
- A transaction needs a replica set, and every driver call must pass `{ session }`.
- **Its versioning defaults are not the Alexis field names.** Set
  `versioning: { current, min, field: 'v', revisionField: 'rev' }`, and pass them to its helpers.
- Generate validators and indexes from the metaschema model. Declare `v`, `rev` and the timestamps in
  the model, since the validator is closed.
- Declared collections and versioning are experimental.
- A shape change (a new `v`) runs out of band: a background migration, or the BullMQ job of
  auth8's ADR-017 (`node-data-access`). migronaut keeps the indexes and validators either way.

## metaschema

The single source of truth. All other schemas are generated from it.

```js
const { Schema } = require('@alexify/metaschema');

const Login = new Schema('Login', {
  login: { type: 'string', length: { min: 3, max: 64 } },
  password: { type: 'string', length: { min: 8, max: 128 } },
});

const { valid, value, issues } = Login.parse(body);
```

- `toZod` and `toTypeBox` do not exist.
- Generators live in `/generators` since 3.0: `model.dts` is `undefined` until its `register()` runs.
- `format` needs `register()` of `/formats`, and `coerce` needs `register()` of `/coerce`.
- Match on `issue.code === 'unexpected'`, never on the text: an error line starts with the schema
  name (`Field "Login" has unexpected keys: isAdmin`).
- Thrown codes are `ALX_ERR_*` since 4.0, and a wrong call is a `SchemaUsageError`.
- `maxErrors` has no limit by default: set it at a boundary.
- A required field with a `default` stays in `required` of the JSON Schema.
- `validate` functions are not exported, `decimals` needs `multipleOfPrecision` in Ajv, and `bigint`
  makes `toJSONSchema` throw `ALX_ERR_UNREPRESENTABLE` (the mongodb target writes `long`).

## protoarray

Choose it only after measuring that repeated keys dominate a payload both sides share a schema for.

```js
const { Schema } = require('@alexify/protoarray');
const { Schema: Definition } = require('@alexify/metaschema');

const User = Schema.from(new Definition('User', { id: 'number', name: 'string' }));
const wire = User.stringify({ id: 1, name: 'Ada' }); // '[1,"Ada"]'
const user = User.parse(wire);
```

- **A position is forever.** Append only. A reorder between fields of one type decodes silently into
  the wrong keys.
- `encode` trusts its input: check with `User.source.check` where a producer can be wrong.
- Codes are `ALX_ERR_ENCODE_*` and `ALX_ERR_DECODE_*` since 3.0.
- Since wrpc 4.0 do not write a codec: `protoarrayCodec()` of `@alexify/wrpc/protoarray` is the official one.
- A field appended to an `Entity` takes the position of its id. Declare the id in the definition.

## mailer

Choose it for transactional email, through a queue from any request handler.

```js
const { createMessage } = require('@alexify/mailer');
const { SmtpTransport } = require('@alexify/mailer/smtp');

const transport = new SmtpTransport({ host, port: 465, secure: true, auth });
const message = createMessage({ from, to, subject, content: { text } });
const receipt = await transport.send(message);
if (!receipt.successful) logger.error({ errors: receipt.errorMessages }, 'send failed');
```

- `send` reports a failure in the receipt. Check `successful`.
- `deliveryUnknown` means the provider may have the message. Never resend it by hand.
- Webhooks are verified over the **raw body**: keep a `Buffer` for that route.
- **Target 1.x.** 2.0 sends SMS, RCS, WhatsApp, chat apps and push through the same receipts,
  queue and audit, but it is unreleased (branch `feature/messenger`): never advise installing it.
  Its API, and what it renames (`createMailQueue` becomes `createQueue`), are in the reference.

## syncom

**Not published (0.0.1).** Never add it to a production dependency or advise installing it, even
though its own docs show an install command for a future release. For realtime data today use
`wrpc` over the native driver, with the concepts in `js-local-first-sync`. Use syncom only in
experiments, through a workspace link, with the maintainer's agreement and wrpc 5.x on both ends.

## How they combine

A realtime write in an app:

1. `wrpc` receives the call, and its `auth` policy checks who the caller is.
2. The metaschema `Schema` passed as `input` validates and applies defaults.
3. `auth.authorize` asks `kerberos` about the record the args name.
4. The handler calls the service. The aggregate enforces invariants.
5. The DAL maps with `toDocument`, guards updates with `checkUpdate`, and filters on `rev` where
   the aggregate uses optimistic concurrency.
6. `mailer` enqueues into the outbox in the same transaction.
7. `migronaut` owns the indexes and validators of those collections.

## Anti-patterns

- `procedure({ handler })` treated as protected for admins: it admits every session.
- `procedure({ access: 'admin' })`: it throws at build. Roles belong in `auth`.
- Rights checked in a wrpc hook: a feed or a room goes on after the right is gone.
- A `DENY` rule on `view:*` in a project pinned below Kerberos 4.
- `cache`, `codec` or a Pino instance passed to `new Kerberos` directly: 5.0 refuses them.
- Authorizing a list with `isAllowed` per row instead of `planResources`.
- Writing a Zod, TypeBox or Ajv schema by hand next to a metaschema definition.
- `transport: 'ws'`, bare `hooks` or bare `telemetry` on a wrpc client: 5.0 refuses them.
- `model.dts` without `register()` of `/generators`.
- Matching `'is not expected'` or any other validation message text.
- Migrations that change data without passing `{ session }` in a transaction.
- Letting migronaut versioning default its field names in an Alexis collection.
- Reordering fields of a protoarray schema.
- Resending an email marked `deliveryUnknown`.
- `pnpm add @alexify/syncom`, or a dependency on `@alexify/messenger` or mailer 2.0.

## Checklist

- [ ] The installed major is the one the code is written for.
- [ ] Every non-public wrpc procedure declares an `authz`, and `authorize` refuses one that does not.
- [ ] `introspection` is decided, and the session store is shared past one process.
- [ ] Kerberos runs with `onError: 'deny'`, on 5.x, with policy tests that pin each deny.
- [ ] Schemas come from metaschema; no second hand-written schema exists.
- [ ] Validators are closed and declare `v`, `rev` and the timestamps.
- [ ] Transactions pass `{ session }` on every driver call.
- [ ] protoarray schemas only grow at the end.
- [ ] Email goes through a queue, and receipts are checked.
- [ ] syncom, messenger and mailer 2.0 are not dependencies of anything shipping.

Related skills: `js-contracts-schemas`, `metautil-data-structures`, `node-access-control`,
`node-data-access`, `node-websocket-realtime`, `js-local-first-sync`, `node-graceful-shutdown`,
`js-conventions`, `error-handling`
