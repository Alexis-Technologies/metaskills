# Changelog

All notable changes to **alexiskills** (`@alexify/metaskills` on npm) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.6.0] - 2026-12-30

A minor release: the skills follow `@alexify/wrpc` 5.1 and the `main` of `@alexify/syncom`. They described
wrpc 4.1 and an older syncom, and several examples no longer started. A server on wrpc needs no change. A
client does.

### Changed

- **A wrpc client takes what it uses as a value** since 5.0: a transport class, `defineHooks()`,
  `createTelemetry()`. `transport: ['ws', 'sse']`, bare `hooks` and `connect(url, { worker })` are a
  `ConfigError`. `alexis-libraries` has the table from 4.x, and every example follows it.
- **An app on syncom opens offline without a loop of its own.** `WrpcClient.start()` with `retry` replaces
  the `keepDialing` of `js-local-first-sync`.
- **Rights in syncom belong to the user.** `unit({ authorize })` is refused. The `auth` policy of wrpc says who
  may call, `unit({ scopes })` what the user may have, and `authorizeWrite` reads `peer.principal`.
- **`retry` of a wrpc client** holds for feeds since 4.2, so the skills turn it on for them and give every
  write `{ retry: false }`.
- **Worker threads of wrpc** stay `@experimental`. The pin is `~5.1.0`.
- The reference of syncom is written anew: `/all` and the plugins of the lean core, `host` on a server, the
  engine a browser has to name, `ALX_ERR_*` codes, and wrpc 5.0 on both ends.

### Added

- **A SharedWorker that syncs for every tab**, in `syncom-client.md` of `js-local-first-sync`: one database,
  one connection, and the tabs' own calls over it. `keepOpen` shares one client between syncom and the app.
- **`WrpcClientProxy` with `pages`**, in `pwa-storage.md`: a share of the connection for each tab.
- **One telemetry value** for a wrpc server, its clients, its threads and syncom, in `node-observability`.
- **The subpaths `/hooks`, `/telemetry` and `/worker/router`**, in `alexis-libraries`.
- **An `'error'` nobody listens for is printed** by a wrpc client at every failed attempt, under
  `logger: false` too. The skills say to listen.

### Fixed

- **`retry` sends a call again that was cut off in flight**, and one whose thread died: both end in a 503.
  The skills said that wrpc only rejects it.
- **The leader of `openShared()` registers the server.** The example of `js-local-first-sync` never called
  `addNode()`, so a first open did not sync.
- **`validate()` in the example of syncom** needs `/all`: the core has no hash chain.
- **The `conflict` event of syncom** carries `sid`, not `id`, and its codes are `ALX_ERR_LOCKED`,
  `ALX_ERR_QUOTA`, `ALX_ERR_UNPERSISTED`, `ALX_ERR_NOT_LEADER` and `ALX_ERR_LEADER_LOST`.
- **OPFS is the default of syncom under `/all` only.** The core has no engine in a browser.

### Upgrading from 1.5.0

1. Move to `@alexify/wrpc` 5.1.0. The wire is that of 4.x, so the ends move in any order. Start each client
   once: an old form throws a `ConfigError` that names the import.
2. Turn on `retry: { attempts: Infinity }` for a client with feeds, and give each call that writes
   `{ retry: false }` or an operation id the server deduplicates.
3. Pin `~5.1.0` where you use `/worker` or `/worker/router`.
4. With syncom, replace `unit({ authorize })` by the `auth` of wrpc and `unit({ scopes })`, dial with
   `WrpcClient.start()`, and match `ALX_ERR_*` codes.
5. Keep the default `generateId` of a server whose clients share the connection of a worker.

## [1.5.0] - 2026-12-26

A minor release: the skills follow `@alexify/wrpc` 4.1 and its worker threads. They described 4.0. No example
broke, but what they said of threads, shared ports and SSE no longer held for wrpc.

### Added

- **`references/wrpc-threads.md` of `node-multithreading`**: a wrpc procedure that computes says
  `worker: { exclusive: true }` and runs in a thread group. When to use one, the Fastify plugin, what a
  handler finds in a thread, what a caller gets when one dies, and a group over your Piscina.
- **Threads of one process** in `wrpc-cluster.md` of `node-scaling-highload`: a server in every thread,
  `host.shared`, one port or several, and the limits that count per thread.
- **The subpaths `/worker` and `/worker/piscina`**, the `worker` option of a procedure, `workers` and
  `reusePort` of a server, and `WorkerError`, in `alexis-libraries`.
- **The metrics `wrpc.worker.*`**, an alert on deaths, and the log event `worker.blocked`, in
  `node-observability`.
- **How thread groups stop**, in `node-graceful-shutdown`: after the `drain` of the Fastify plugin, with one
  of their own, and a grace period that covers both.

### Changed

- **Piscina is the pool for work outside wrpc.** `node-multithreading` named it for every app. Worker threads
  of wrpc are `@experimental`, so the skills pin `~4.1.1`. Replicas stay the default topology.

### Fixed

- **Threads can share a port.** `node-multithreading` and `node-scaling-highload` said that each needs its
  own. On Linux with Node.js 22.12+ they share one through `reusePort`.
- **SSE needs sticky routing between processes only.** Threads of one process hand a POST to the thread that
  holds the channel. A broken stream resumed at another thread still gets a 409.
- **A cancelled call does not always end its thread.** That holds for a task of Piscina with a `signal`, not
  for a wrpc procedure.
- **`connectChat` of `node-websocket-realtime` closes its client when the join is refused.** After a 403 the
  client stayed open, out of reach of the caller, and kept reconnecting.

### Upgrading from 1.4.0

1. Move to `@alexify/wrpc` 4.1.1. Nothing has to change in a service without threads. Skip 4.1.0: there every
   procedure with `worker` answers a 500 under an `auth` that has no `authenticate`.
2. Pin `~4.1.1` once you use `/worker`.
3. If your `authenticate` copies the principal, let it answer `null` for a `null` one. A bare
   `{ ...principal }` admits an unknown token.
4. Raise `FASTIFY_CLOSE_GRACE_DELAY` above the `drain` of the plugin and of the thread groups together.

## [1.4.0] - 2026-12-26

A minor release: the skills follow `@alexify/kerberos` 5.0. They described 4.3, and the examples with a
query plan, a stored policy or a logger no longer worked.

### Changed

- **The skills target Kerberos 5.x.** `alexis-libraries` and `node-access-control` say why 4.3.0 is not
  enough either. Run on both versions, 4.3.0 allowed what an `async` condition, a misspelled `DENY` rule
  or a corrupt cached policy had to refuse.
- **The parts of the engine come from subpaths**: `planner` and `PlanKind` of `/planning`,
  `createPolicyCache` and `createCacheReader` of `/caching`, `createSafeExprCodec` and
  `deserializePolicy` of `/codec`, `createLogger` of `/logging`. Every example follows, the Fastify plugin
  of `node-layered-architecture` included.
- **Attribute schemas come from metaschema.** The schema builders of 4.3 are gone, and with them the
  advice to use them as they are. `alexis-libraries` shows the `schemas` option and `createSchemas`.

### Added

- **A table from 4.x to 5.0** and a table of the `ALX_ERR_*` codes with what follows `onError`, in
  `alexis-libraries`.
- **What `onCorruptPolicy`, `onExhausted` and `breaker` of a policy cache decide**, in
  `node-access-control`: two of them can turn a lost deny into an allow.
- **A list through relations.** `planReports` of `node-access-control` expands a `relation` operand and
  cuts the type off the references of `lookupResources`. Left on, a `DENY` lets every forbidden row
  through.

### Fixed

- **A session with no roles gets a 403.** Kerberos 5.0 throws on an empty `roles`, whatever `onError`
  says, so the guards of the skills answered 500 in Fastify and a retryable 503 in wrpc. They refuse
  before the call.
- **The tenant rule of `node-access-control` allowed when both tenants were missing**, since
  `undefined === undefined`. It tests the principal's side first.
- **`withDomainErrors` of `node-websocket-realtime` maps only `DomainError` and `DalError`**, as
  `error-handling` asks. By code alone, an `ALX_ERR_VALIDATION` of a library reached the client as a 400.
- **`onTruncated` of a `RelationResolver` defaults to `'throw'`.** The skill said that a lookup stops
  silently.
- **The channel of `node-observability` did not exist.** `alexify:kerberos:check` is replaced by a neutral
  example for a library, and by a subscriber of the real `alexify:kerberos:request`.

### Upgrading from 1.3.0

1. Move to `@alexify/kerberos` 5 with the table in `references/kerberos.md` of `alexis-libraries`, and
   start the app once: an option of 4.x is refused at construction.
2. Pass `planner` where the code calls `planResources`.
3. Refuse a principal with no roles before `isAllowed`, or give every account a base role.
4. Pass `id: 'new'` in a check of an object that does not exist yet, and skip `checkResources` for an
   empty list.
5. Cut the type off what `lookupResources` returns before it goes into a filter.
6. Guard a comparison of two attributes that may both be missing.
7. Map error codes to a 4xx only for your own classes.

## [1.3.0] - 2026-12-25

A minor release: the skills follow `@alexify/wrpc` 4.0, `@alexify/protoarray` 3.1 and
`@alexify/migronaut` 3.0. They described wrpc 2.2, protoarray 2.1 and migronaut 2.5, and one example
no longer started.

### Changed

- **Rights in wrpc are its `auth` policy, not a hook.** `auth.authorize` gets the validated args and
  allows only with `true`, a procedure declares `auth: { authz }` in place of `meta.authz`, and the
  policy is asked again while a feed or a `context.join` room lasts. `node-websocket-realtime`,
  `node-access-control`, `alexis-libraries` and `js-local-first-sync` show it.
- **A session's state is `{ id, roles }`**, not `{ user: { id, roles } }`: it is `context.principal`, and
  `id` is what `revoke({ subject })` and `recheck({ subject })` name.
- **Revocation crosses instances.** `node-crypto-auth` and `node-scaling-highload` said that a logout
  reaches one instance. Under `auth` with a backplane it reaches all of them.
- **A wire status is thrown as `new WrpcError(message, { code })`.** Of any other error wrpc reads only a
  `code` from 400 to 599. `error-handling` says so.
- **Rooms are joined again by the client on `'reconnect'`**, so the right is asked again. A re-join in
  `onConnect` asks none.
- **protoarray 3.1**: `ALX_ERR_ENCODE_*` and `ALX_ERR_DECODE_*` codes, `strings: 'utf8'`, and the official
  codec `@alexify/wrpc/protoarray` in place of a hand-written one.
- **migronaut 3.0**: `ALX_ERR_*` codes, the renamed environment variables, refused exports, `signal`
  on the run methods, and `stop()` before `disconnect()`.

### Fixed

- **The session check before the `101`.** The `createGatedEngine` of `node-websocket-realtime` threw at
  `register` on wrpc 4.0. A `handshake` hook of `wrpcFastify` replaces it.
- **The rate limit of `wrpc-patterns.md`** was keyed by `context.client` and never limited HTTP, where
  every request is a client of its own. It is keyed by the user or the address.
- **What the skills said of wrpc**, each checked against 4.0.0:
  - `output` is checked only under `validation: { output: true }`;
  - the compilers are `validatorCompiler` and `serializerCompiler`, and `validation: { ajv }` is refused;
  - a `timeout` aborts `context.signal`, and counts the hooks and the queue;
  - `onRequest` gets no `args`, and `preSerialization` and `onSend` run for every value of a feed;
  - an anonymous caller gets 401 under `auth`, and 403 without it;
  - an `undefined` `cluster.secret` leaves the cluster unsigned without a word.
- **wrpc beside a Fastify access guard.** Its routes declare no `config.access`, so the guard of
  `node-access-control` refuses to start until their prefix is reviewed. Since 4.0 the guard and every
  global hook also run on the WebSocket upgrade.

### Upgrading from 1.2.0

1. Move the Kerberos hook of a wrpc router into `auth: { authorize }`, and `meta.authz` into
   `auth: { authz }`. Return `true` for `system/introspect`, and `false` where no `authz` is declared.
2. Start sessions with `{ id, roles }` at the top of the state, and read `context.principal`. Sessions
   already stored as `{ user }` need a new sign-in.
3. Replace an `engine` wrapper that checks the session with `handshake: { preValidation }`.
4. Mount a syncom unit as `{ ...unit, auth: { authorize: false } }`.
5. Start each server once before a deploy: wrpc 4.0 refuses an option it does not know.
6. Rename `MIGRONAUT_LOCK_TTL` and `MIGRONAUT_COLLECTION` to `MIGRONAUT_LOCK_TTL_SECONDS` and
   `MIGRONAUT_MIGRATIONS_COLLECTION`.

## [1.2.0] - 2026-11-25

A minor release: every error class takes `(message, options = {})`, as `Error` does, so an error
is constructed the same way in every layer and every library, and the skills follow
`@alexify/metaschema` 4.0.

### Changed

- **Error classes take `(message, options = {})`.** `options` holds `cause` and the class's own
  fields (`code`, `details`, `statusCode`, `retryAfterMs`), and the constructor passes it to
  `super` whole, so `cause` is set only when given. The old `DomainError` passed `{ cause }` on
  and left an own `cause` that was `undefined` on every error. `new DomainError(code, { message,
  cause, details })` is now `new DomainError(message, { code, cause, details })`, with
  `ALX_ERR_DOMAIN` as the default code. `error-handling` states the rule, and every example
  follows it: `DomainError`, the `DalError` family, `ConfigError`, `OptionsError`, `ClosedError`,
  `CacheError`, `ContractError`, `CircuitOpenError`, `HttpError` and `UpstreamError`.
- **A subclass with a fixed code keeps the signature** and sets its code with a field
  (`override readonly code = 'ALX_ERR_DAL_NOT_FOUND'`). `DocumentNotFoundError`,
  `ConcurrentUpdateError`, `InvalidQueryError` and `TransactionError` take the message their
  caller writes; `DuplicateKeyError` reads `fields` and `DocumentValidationError` reads `issues`
  from `options`.
- **The `HttpError` of `node-security` carries `statusCode`**, as `error-handling` asks, not
  `status`.
- **metaschema 4.0.** `alexis-libraries`, `js-contracts-schemas` and `node-config` follow
  `@alexify/metaschema` 4.0.0: every code it throws is `ALX_ERR_*`, a wrong call is a
  `SchemaUsageError` (a `TypeError`, exported by the core and `/definition`), and a wrong option
  of any call is `ALX_ERR_INVALID_OPTION`. `node-config` requires `^4.0.0`.

### Added

- **metaschema at a trust boundary.** `maxErrors` (no limit by default: 1,000 wrong items gave
  1,000 issues), `maxDepth`, `root`, `references`, the `uk` locale, `result.flatten()` and
  `tree()`. The Fastify compiler of `js-contracts-schemas` passes `maxErrors`, and an `exception`
  issue, which carries the text a `validate` threw, maps to 500 at the boundary.
- **`schema.warnings` and `model.warnings`** (`ambiguous-kind`, `unbounded-pattern`,
  `missing-reference`), asserted empty in a test.
- **`/stream` and `/compile`.** `concurrency`, `maxInvalid` and `transform`; `ALX_ERR_INVALID_RECORD`
  carries the record, so it is never logged raw. `jit: 'auto'` keeps the closures silently under
  `--disallow-code-generation-from-strings`, which `node-security` recommends.
- **A `scripts` check in `npm-publish`**: no `release` or `publish` script that bumps, tags or
  publishes. metaschema dropped its `release` in 4.0.

### Fixed

- **What the skills said of metaschema**, each row checked against 4.0.0:
  - an error line starts with the schema name, `Field "Login" has unexpected keys: isAdmin`, and
    `""` only for `Schema.from` or `{ root: '' }`;
  - a kind is a kind name holding a **plain** object: a list, a `Schema`, a built field or a
    function under a kind name is a field, while a PascalCase key holding a nested struct is still
    a kind, and only `ambiguous-kind` says so;
  - `~standard.validate` returns a promise when a validator, a decoder or a `checkType` is an
    `async function`;
  - `{ registry: 'isolated' }` is the fourth argument of `new Model`: passed third, it became
    `model.database`;
  - `partial` also takes `keys` and `defaults: true`, and `deep` stops at collections, tuples,
    unions and references;
  - `fromDocument` needs `register()` of `/coerce`, or `coerce: false`;
  - a reference to a memory kind is the embedded record, not an id;
  - `validate` may also return `null`, `false`, an issue or a list of them, and a throw is an
    `exception` issue;
  - `bigint` makes `toJSONSchema` throw `ALX_ERR_UNREPRESENTABLE`, `unrepresentable: 'any'`
    renders `{}`, and the mongodb target writes `bsonType: 'long'`;
  - with `discriminator: 'type'`, every branch starts with `Struct: {}`.
- **`node-tooling-testing` on an 18.12 floor.** Node.js 18.12 has neither `t.after` (18.13) nor
  `mock.timers` (18.19): a suite held to it closes with an `after` hook or `try`/`finally` and
  injects the clock.
- **The examples of `js-conventions` name booleans with `is` and `has`**, as its rule asks:
  `isArrow`, `hasCtrl`, `hasSuffix`, `isLive`.

### Upgrading from 1.1.2

1. Swap the arguments of each custom error class: `constructor(message, options = {})`, the code
   and the other fields read from `options`, and `super(message, options)`.
2. Rewrite the calls: `new DomainError('ALX_ERR_CONFLICT', { message: 'Login is taken' })` becomes
   `new DomainError('Login is taken', { code: 'ALX_ERR_CONFLICT' })`. A call that passed only a
   code now writes its message.
3. Where a library exports its error classes, their constructors are public API: the change is
   breaking there and waits for the library's next major version.
4. On metaschema 4.0, compare thrown codes with the `ALX_ERR_*` names (search for `'ERR_`), set
   `maxErrors` at each boundary, and assert `schema.warnings` empty.

## [1.1.2] - 2026-11-25

A patch release with two exceptions that wrpc measured and needed: library code may loop with
`for...of` and `for...in`, and a loop that replaces an array method skips holes as the method did.

### Changed

- **`for...of` and `for...in` are allowed in every layer**, library `src/` included. `for...of`
  goes over any iterable, `for...in` over a plain object, a literal or JSON. On a small object
  `for...in` beats `Object.keys` with an index loop: wrpc's `bench/object-walk.js` walked 7
  headers at 9.9 M ops/s against 6.8 M. `Object.keys` stays for a large dictionary (1,000 rooms:
  29,000 against 22,000), a class instance and input of unknown origin, and `for...in` never
  walks an array. A hot path keeps the loop its benchmark picks. `js-conventions` and
  `js-data-structures` say so.
- **A sparse array from the caller keeps working.** A loop that replaces `every`, `some`,
  `forEach`, `filter`, `map`, `reduce` or `flatMap` on an array the caller passes skips holes
  with `if (!(i in list)) continue;`, as the method did. `find`, `findIndex`, `for...of` and an
  index loop read a hole as `undefined`. Arrays the code builds still have no holes.

### Upgrading from 1.1.1

1. Nothing has to change: `Object.keys` with an index loop stays valid.
2. Check the loops that replaced array methods on caller input, such as options, and skip holes
   where the method skipped them.

## [1.1.1] - 2026-11-25

A patch release: the App profile runs its sources in development again, as auth8's ADR-016
describes, and CI may start below an `engines` floor that the package manager cannot run on.

### Fixed

- **Relative imports in TypeScript apps end in `.ts` again.** 1.1.0 asked for `.js`, which Node.js
  does not map to a `.ts` file, so an app could no longer run its sources in development. An app
  runs `src/` through Node's type stripping in development and the `tsc` build in `dist/` in
  production. `tsconfig.json` allows `.ts` specifiers, and `tsconfig.build.json` rewrites them
  with `rewriteRelativeImportExtensions`.
- **Import aliases and workspace packages resolve to the sources under a `source` condition** and
  to `dist/` by default. Aliases have no extension (`#shared/app/access`), development runs
  `node --conditions=source`, and a workspace package exports `source`, `types` and `default`.
  Production never loads a `.ts` file, which Node.js refuses under `node_modules`, where
  `pnpm deploy` copies a workspace package.
- **CI below an unreachable floor.** When the package manager cannot run on the floor of
  `engines` (pnpm 10 needs Node.js 18.12), the matrix starts at the lowest version it runs on,
  `engines` stays, and the project's CLAUDE.md records the gap.
- **Paths that only worked from the build.** A Piscina worker takes the extension of the file
  that starts it, and the migronaut config of `node-data-access` is `migronaut.config.ts`.
- **The image install of `dependencies.md`** is `pnpm deploy --prod`, as in `node-deploy`, not
  `pnpm install --prod`.

### Upgrading from 1.1.0

In an app that moved its relative imports to `.js` for 1.1.0:

1. Rename the relative specifiers back to `.ts`, set `allowImportingTsExtensions` in
   `tsconfig.json` and `rewriteRelativeImportExtensions` in `tsconfig.build.json`.
2. Write the aliases without an extension, with `source` and `default` targets, and run
   development with `node --conditions=source`.
3. Give each workspace package `source`, `types` and `default` exports and `"files": ["dist"]`.

## [1.1.0] - 2026-11-25

The skills agree with themselves and with the Alexis libraries. A review of the ten sibling
repositories found 23 places where the skills contradicted each other or their own lint, and
rules the libraries had proven that the skills lacked. The maintainer settled each one.

### Changed (breaking)

- **Strict comparisons, `null` included.** The lint drops `null: ignore` from `eqeqeq`, as the
  text of `js-conventions` always said. "null or undefined" is `x === undefined || x === null`.
- **`return void fn()` is the call-then-return, and `no-void` is off.** The skill asked for it
  while the lint refused it.
- **`describe` and `it` only, and every `it` title starts with `should`.** Libraries assert with
  `node:assert/strict`.
- **Error codes start with `ALX_ERR_`**, as Fastify's start with `FST_ERR_`: `ALX_ERR_VALIDATION`,
  `ALX_ERR_DAL_CONFLICT`. Codes of Node and of other libraries stay as they are, and so does the
  numeric `error.code` of a wrpc hook, which is wrpc's wire status. Every code a library throws is
  a union in its `.d.ts` and a table in its docs.
- **One `DomainError`.** `new DomainError(code, { message, cause, details })`, always thrown. Three
  skills used three signatures, and one returned it.
- **Invalid arguments and config of a library** throw the library's own class with a code, not a
  bare `TypeError`.

### Changed

- **Named exceptions instead of absolute bans.** `String()` for a value that may be a symbol,
  `delete` on dictionaries and on data whose missing key means something, `Object.entries` outside
  hot paths and library `src/`, `Object.create(null)` for dictionaries and peer-keyed tables.
- **Array destructuring** is banned in library `src/` only; apps and tests may use it.
- **Line breaks of a `require` belong to oxfmt**: one module per statement.
- **Comments say why.** The documentation of a public API is JSDoc in the handwritten `.d.ts`.
- **`toSorted`, `toReversed` and `with` by the engines floor.** On Node 18 a fresh copy is sorted in
  a statement of its own.
- **Relative imports in TypeScript apps end in `.js`.**
- **A library may print important messages to `console` when no logger is passed**, and then has
  `logger: false` to silence them.
- **CHANGELOG headings.** Keep a Changelog, plus `Changed (breaking)`, `Documentation`,
  `Upgrading from X.Y` and `Tooling`. The release commit is `chore(release): X.Y.Z`, and the
  package goes out with `pnpm publish` only.
- **`node-data-access` follows auth8's ADR-017**: `v` and `rev` as it defines them, `rev` not on
  every write, six actor types, and shape migrations as a BullMQ job beside migronaut.
- **`alexis-libraries` describes the unreleased mailer 2.0** next to 1.x, and lists messenger as
  not published.
- **`src/` of a library** is laid out by subpath or feature, with kebab-case file names, instead
  of "flat".

### Added

- **Rules the libraries proved.**
  - Never spread a data array into arguments, and a peer-grown queue is never an `Array` with
    `shift()`.
  - Barrels by name, an export-parity test and a tarball smoke test.
  - A runtime tier by package name, and CI on the exact engines floor.
  - Observers never fail the operation they watch.
- **The tests of an app under `src/`** may use array iteration methods: the lint exempts them.

### Fixed

- **Contradictions between skills.** Membership lists are a `Set`, fixed tables are literals, Map
  iteration has one rule, `node-tooling-testing` no longer says that oxlint has no stylistic rules,
  and the `examples.md` of `js-conventions` follows its own iteration rules.
- **The mailer 1.x reference.** Its queue example called `createQueue`, which 1.2.1 exports as
  `createMailQueue`, and it listed `/webhooks/<provider>` entries that first appear in 2.0.
- **The stale ADR-017 line.** `document-conventions` said auth8 used double-underscore system
  fields; ADR-017 names them `v` and `rev`.

### Tooling

- **The lint of this repository** turns off `no-void`, compares `null` strictly, and lets the tests
  of an app under `src/` use array iteration methods.
- **Its own tests** are `describe` and `it('should …')` with `node:assert/strict`.

### Upgrading from 1.0

In a library or app that copied the lint of alexiskills:

1. Remove `no-void` and the `null` option of `eqeqeq`, then rewrite `fn(); return;` as
   `return void fn()` and `== null` as strict comparisons.
2. Rewrite flat `test()` calls as `describe` and `it('should …')`.
3. Rename error codes to `ALX_ERR_*` in the next major, since consumers match on them.
4. Throw the library's own error classes for invalid arguments.
5. Give a library that prints to `console` without a logger the `logger: false` option.

## [1.0.1] - 2026-11-24

A patch release: `node-config` follows `@alexify/metaschema` 3.4.1, and the guide says when
`prepare` relinks the skills.

### Changed

- **`node-config` on metaschema 3.4.1.** An environment schema is a plain definition again, and
  `Config` is `InferOutput` of it: 3.4.1 reads upper-case keys as fields, so the `schema` wrapper
  and the generated `config.types.ts` are gone. `alexis-libraries` lists 3.4.1.
- **When `prepare` runs.** The packs guide says that pnpm skips it when an install changes nothing,
  so a change of packs needs `pnpm run prepare`.

## [1.0.0] - 2026-11-24

The first version of alexiskills, a mechanical fork of
[metarhia/metaskills](https://github.com/metarhia/metaskills) v1.0.6 (commit `ab13efe`): 37 skills
for the Alexis stack in seven packs, and a CLI that links them next to a project's own skills.

### Added

- **Seven base skills.** `js-conventions`, `js-data-structures`, `data-structures`,
  `metautil-data-structures`, `js-gof`, `error-handling` and `npm-publish`.
- **27 skills for the Alexis stack.** Runtime and async, architecture, data access, HTTP, security,
  realtime, tooling, and `alexis-libraries`, a guide to the `@alexify/*` packages. They are adapted
  from course-based skills to Fastify, a DAL over the native MongoDB driver, `@alexify/metaschema`
  as the single source of schemas, oxlint and oxfmt. An app is laid out as modules by business
  context, each with `domain/`, `app/`, `infra/` and `presentation/` and its tests beside the code.
- **Skill packs.** `alexiskills claude --pack backend,security` links `core` and the chosen
  packs instead of all 37 skills, so their descriptions fit an agent's context.
- **Three skills from the auth8 material.** `node-config` (one validated environment schema,
  secrets, feature switches, no `NODE_ENV`), `node-deploy` (multi-stage images with pnpm, Fly.io and
  Vercel) and `node-observability` (OpenTelemetry traces and metrics, Pino with trace ids, alerts).
  The rest of auth8's skills went into existing ones: a circuit breaker, Playwright and load
  profiles, fastify-cli settings, the strangler, stale reads under pressure, Piscina and capacity
  arithmetic.
- **Project skills next to the links.** A directory of the project's own skills in
  `.claude/skills` stays, and the package skills are linked next to it, with or without `--pack`.
  A project skill wins over a package skill of the same name. The links go into a managed block of
  `.gitignore` and `.npmignore`, so the project skills stay tracked.
- **Repository gates.** oxlint, oxfmt, `node:test` with c8, context budgets for skills, a tarball
  check, a generated skill catalog and CI on Node.js 18 to 26.
- **Documentation site.** A VitePress guide and a catalog generated from the skills, at
  <https://alexiskills.vercel.app> with a sitemap and canonical URLs.

### Changed

- **Alexis toolchain in the skills.** oxlint and oxfmt instead of ESLint and Prettier, pnpm instead
  of npm, 100 or 120 columns by project, CommonJS without `'use strict'`, and one-pass loops in
  `src/` of libraries and apps.
- **The command is `alexiskills`.** A scoped bin name would still install `metaskills` and
  clash with `metarhia/metaskills`. Its logic moved to `src/link.js` behind
  `bin/alexiskills.js`.
- **`error-handling` is rewritten.** A Fastify boundary, DAL errors, retry only for transient
  failures, and a process policy that ends in a graceful shutdown.
- **Short descriptions.** At most 200 characters each and 5100 in total, because all descriptions
  share about 1% of the context window.
- **`js-data-structures` without the upstream splice.** v1.0.6 has fragments of the
  `data-structures` classes inside its examples; they are removed.
- **One way to start a Fastify app.** `node-graceful-shutdown` covers `fastify start`, where
  fastify-cli owns the signals, and an entry of your own, and never both.

### Removed

- **Automatic install.** The CLI no longer runs `npm install metaskills`, which would install the
  upstream package. It prints the command to run instead.

### Fixed

- **Duplicate frontmatter key.** `js-data-structures` declared `description` twice.
- **IDE names from `Object.prototype`.** `alexiskills constructor` is now an unknown IDE.
- **Closed stdin in the menu.** The CLI reports an invalid choice instead of ending silently.
- **Unsafe examples in the adapted skills.** A weak scrypt policy, a ReDoS in an email regex, an SSRF
  filter that passed `::` and NAT64, an auditor role that could delete, a request that crashed the
  process during shutdown, and undeclared access that admitted any session.

## Upstream history (metarhia/metaskills)

The releases of the project this one was copied from, up to the commit of the fork.

### [metaskills 1.0.6][upstream-1.0.6] - 2026-10-31

- Added skill validation for frontmatter, context size, and relative links
- Added agent evaluation scripts for skill selection and generated code
- Symlinked each IDE target directory:
  `.cursor/skills`, `.claude/skills`, and the other rows to the package
  skills folder, so agents load `<target>/<skill-name>/SKILL.md`; migrated
  legacy links and preserved directories containing users' own skills
- Merged JavaScript style guidance into js-conventions and expanded examples and
  performance guidance
- Expanded js-gof with structural patterns and moved examples into JavaScript files
- Updated data-structure, error-handling, and npm-publish guidance
- Updated development dependencies
- Removed duplicate development dependency entries from package.json

### [metaskills 1.0.5][upstream-1.0.5] - 2026-08-06

- Added skills: data-structures, metautil-data-structures
- Updated js-data-structures skill
- Fixed scripts code style

### [metaskills 1.0.4][upstream-1.0.4] - 2026-03-19

- Added GoF creational patterns
- Fixed npm-publish skill

### [metaskills 1.0.3][upstream-1.0.3] - 2026-03-16

- Fixed skills path

### [metaskills 1.0.2][upstream-1.0.2] - 2026-03-16

- Added skills: error-handling, js-data-structures
- Renamed skill to js-conventions

### [metaskills 1.0.1][upstream-1.0.1] - 2026-03-14

- Auto-install as dev dependency when running via `npx`
- Add `*/skills/metaskills` to `.gitignore` and `.npmignore` automatically

### [metaskills 1.0.0][upstream-1.0.0] - 2026-03-13

- Support for Cursor, Claude, Windsurf, and VS Code
- npm package with `npx metaskills` CLI to link skills into IDEs
- Interactive menu when run without IDE argument
- 2 skills: javascript-code-style, npm-publish
- Tests for link-ide script
- Autodetect IDE dirs and link skills without a menu prompt
- Prune stale symlinks on re-run after package update

[unreleased]: https://github.com/Alexis-Technologies/metaskills/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/Alexis-Technologies/metaskills/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/Alexis-Technologies/metaskills/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/Alexis-Technologies/metaskills/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/Alexis-Technologies/metaskills/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/Alexis-Technologies/metaskills/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/Alexis-Technologies/metaskills/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/Alexis-Technologies/metaskills/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/Alexis-Technologies/metaskills/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/Alexis-Technologies/metaskills/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/Alexis-Technologies/metaskills/releases/tag/v1.0.0
[upstream-1.0.6]: https://github.com/metarhia/metaskills/compare/v1.0.5...v1.0.6
[upstream-1.0.5]: https://github.com/metarhia/metaskills/compare/v1.0.4...v1.0.5
[upstream-1.0.4]: https://github.com/metarhia/metaskills/compare/v1.0.3...v1.0.4
[upstream-1.0.3]: https://github.com/metarhia/metaskills/compare/v1.0.2...v1.0.3
[upstream-1.0.2]: https://github.com/metarhia/metaskills/compare/v1.0.1...v1.0.2
[upstream-1.0.1]: https://github.com/metarhia/metaskills/compare/v1.0.0...v1.0.1
[upstream-1.0.0]: https://github.com/metarhia/metaskills/releases/tag/v1.0.0
