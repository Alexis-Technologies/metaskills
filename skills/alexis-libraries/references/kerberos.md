# @alexify/kerberos

In-process authorization engine with Cerbos-shaped policies: RBAC, ABAC, derived roles, scopes,
ReBAC and query plans. Version 5.0.0, tag `v5.0.0`, Node.js 18+, no runtime dependencies. Runs in
Node.js and the browser.

The main entry is the engine alone. Its other parts are subpaths, and each connects through an option:

| Entry | Holds |
| --- | --- |
| `@alexify/kerberos` | `Kerberos`, `Effect`, the policy classes, the error classes |
| `/planning` | `planner`, `PlanKind`, `expandRelationOperands`, `toCerbosQueryPlan` |
| `/caching` | `createPolicyCache` for the engine, `createCacheReader` for the relation resolver |
| `/codec` | `createSafeExprCodec`, `serializePolicy`, `deserializePolicy` |
| `/logging`, `/telemetry` | `createLogger`, `createTelemetry` |
| `/schemas` | `createSchemas(metaschema)`: the shapes of kerberos itself |
| `/relations` | `RelationResolver`, the Zanzibar-lite ReBAC resolver |
| `/tests` | `KerberosTests`, the declarative policy test runner |
| `/cerbos` | `importCerbosPolicies`, YAML and CEL import |
| `/loader` | `loadPolicyFile`, `loadPolicyDirectory`, `createPolicyBundle`, Node.js only |

## Target 5.x

This skill targets 5.x. Older versions allow what a policy forbids. Below 4.0, a partial wildcard in a
`DENY` rule does not deny:

| Consumer | Pin | Installed | `DENY view:*` on `view:secret` |
| --- | --- | --- | --- |
| `alioth-api`, `alioth-web-app` | `^1.0.0` | 1.0.0 | **allowed** (fail-open) |
| `auth8` | catalog `^2.0.1` | 2.0.1 | **allowed** (fail-open) |
| this skill | | 5.0.0 | denied |

4.3.0 denies that one and still skips what is broken. Run on both versions, each of these was **allowed**
by 4.3.0 and is refused by 5.0.0:

- an `async` condition, whatever it resolves to, because a promise is truthy;
- a `DENY` rule with `effect: 'DENY'`, with `role` for `roles`, or on a derived role nobody defines;
- a corrupt cached policy, read as missing, so the parent scope decided.

A caret range never crosses the major, so a consumer stays exposed until its pin changes. Until then,
do not write partial-wildcard deny rules there. List the actions.

Upgrading is not a drop-in change. 3.0 throws on duplicate policy keys. 4.0 resolves resource-policy
conflicts per principal role, evaluates scoped policies per action and role, makes role policies a
narrowing filter, and turns `Effect` and `PlanKind` into const objects. 5.0 moves options and imports,
and refuses broken policies and arguments:

| 4.x | 5.0 |
| --- | --- |
| `logger: pino()`, `logger: true` | `logger: createLogger(pino())`, `createLogger()` |
| `telemetry: { api }` | `telemetry: createTelemetry({ api })` |
| `cache`, `codec`, `cacheKeyPrefix`, `cacheRetry` | `cache: createPolicyCache(store, { codec, keyPrefix, retry })` |
| `codec: { jsep }` | `codec: createSafeExprCodec({ jsep })`, inside `createPolicyCache` |
| `planResources` out of the box | `planner` of `/planning` as an option |
| `cache` of a `RelationResolver` | `cache: createCacheReader(store, retry)` |
| `z`, `ajv`, `typebox` and the schema builders | deleted: the engine checks every shape itself |

An option of 4.x is refused at construction, and the message names its replacement. Start the app once
and run its policy tests across the upgrade.

## When to choose it

- Roles, ownership, tenancy or attribute rules decide an action.
- The same policy must answer "may this user do X" and "which records may this user see".
- Rules should be data that can be reviewed, tested and audited.

Not for authentication (who the caller is) and not for rate limits. A single `isAdmin` check in a
script does not need an engine.

## Core API

```js
const { Kerberos, Effect } = require('@alexify/kerberos');

const expensePolicy = {
  resourcePolicy: {
    resource: 'expense',
    version: 'default',
    importDerivedRoles: ['common_roles'],
    rules: [
      { actions: ['*'], effect: Effect.Allow, roles: ['ADMIN'] },
      { actions: ['view', 'delete'], effect: Effect.Allow, derivedRoles: ['OWNER'] },
    ],
  },
};

const ownerMatch = ({ P, R }) => R.attr.ownerId === P.id;
const ownerRole = { name: 'OWNER', parentRoles: ['USER'], condition: { match: ownerMatch } };
const commonRoles = { name: 'common_roles', definitions: [ownerRole] };

const kerberos = new Kerberos([expensePolicy], [commonRoles], { onError: 'deny' });

const principal = { id: 'sally', roles: ['USER'] };
const resource = { id: 'e1', kind: 'expense', attr: { ownerId: 'sally' } };
await kerberos.isAllowed({ principal, resource, action: 'delete' }); // true
```

| Method | Returns |
| --- | --- |
| `isAllowed({ principal, resource, action })` | `Promise<boolean>` |
| `checkResources({ principal, resources: [{ resource, actions }] }, effectAsBoolean?)` | `{ kerberosCallId, results: [{ resource, actions, outputs }] }` |
| `planResources({ principal, resource: { kind }, action })` | `{ filter: { kind, condition } }`, needs `planner` |
| `on`, `once`, `off` | lifecycle events that never affect a decision |

An engine with its parts:

```js
const jsep = require('jsep');
const { Kerberos } = require('@alexify/kerberos');
const { createPolicyCache } = require('@alexify/kerberos/caching');
const { createSafeExprCodec } = require('@alexify/kerberos/codec');
const { createLogger } = require('@alexify/kerberos/logging');
const { planner } = require('@alexify/kerberos/planning');

const createEngine = ({ policies, derivedRoles, store, logger }) => {
  const codec = createSafeExprCodec({ jsep });
  return new Kerberos(policies, derivedRoles, {
    onError: 'deny',
    planner,
    logger: createLogger(logger), // Pino: one structured audit entry per action
    cache: createPolicyCache(store, { codec, keyPrefix: 'authz:' }),
  });
};
```

- Pass only the parts the app uses. An unknown option throws, so `{ onerror: 'deny' }` cannot switch a
  protection off.
- Every wait has a limit: `relationsTimeoutMs` and `hooksTimeoutMs` 5000, `retry.timeoutMs` of a cache
  1000. `maxConcurrency` is 64. `0` waits without a limit.
- `logger: false` also silences the console warnings about a failing listener or hook.
- On Node.js every event is also published on `alexify:kerberos:request`, `:decision`, `:plan`,
  `:relations` and `:cache` of `node:diagnostics_channel`.

## Attribute schemas

The engine checks the shape of policies and arguments, not the data in `attr`. A condition that
compares two missing attributes holds, because `undefined === undefined`. Declare what the attributes
are, with metaschema:

```js
const { Kerberos } = require('@alexify/kerberos');
const { Schema } = require('@alexify/metaschema');

const Struct = { unknown: 'ignore' }; // or an attribute the schema does not name is a refusal
const definitions = {
  staff: Schema.from({ Struct, tenantId: 'string' }),
  invoice: Schema.from({ Struct, tenantId: 'string', status: 'string' }),
};

const isSameTenant = ({ P, R }) => R.attr.tenantId === P.attr.tenantId;
const condition = { match: isSameTenant };
const invoicePolicy = {
  resourcePolicy: {
    resource: 'invoice',
    version: 'default',
    schemas: {
      principalSchema: { ref: 'staff' },
      resourceSchema: { ref: 'invoice', ignoreWhen: { actions: ['use', 'create'] } },
    },
    rules: [
      { actions: ['use'], effect: 'EFFECT_ALLOW', roles: ['accountant'] },
      { actions: ['read'], effect: 'EFFECT_ALLOW', roles: ['accountant'], condition },
    ],
  },
};

const options = { onError: 'deny', schemas: { definitions, enforcement: 'reject' } };
const kerberos = new Kerberos([invoicePolicy], [], options);
```

- Under `'reject'` bad attributes deny every action of that resource. `'warn'` only reports.
- `ignoreWhen` lets a check without a record through, such as the boundary action `use`. The principal
  is still checked, so it carries its `attr` there too.
- Only the verdict counts: defaults and coercion of the schema do not reach the conditions. A schema
  that answers with a promise is refused.
- A definition is a Standard Schema, a function or, through `schemas.compile`, a JSON Schema. Generate it
  from metaschema like any other schema of the app (`js-contracts-schemas`).
- `createSchemas(metaschema)` of `/schemas` describes kerberos's own documents and arguments. Use it to
  check a policy before it is stored: `documents.resourcePolicy.check(body).errors`.

## In a wrpc procedure

`access` checks one thing: whether there is a session. Everything finer is the `auth` policy of wrpc
4.0. Run Kerberos in its `authorize`, which is asked for calls, subscriptions and inbound events once
the args are validated. Only `true` allows. Make it fail closed, so a procedure that declares no rule is
refused:

```js
const authorize = async (context, principal, authz) => {
  if (context.method === 'system/introspect') return true;
  if (!authz?.resource || !authz.action) return false;
  const { id, roles } = principal;
  if (roles.length === 0) return false; // Kerberos throws on an empty list
  const resource = { id: authz.resource, kind: authz.resource, attr: {} };
  return kerberos.isAllowed({ principal: { id, roles }, resource, action: authz.action });
};

const handler = async () => loadReport();
const auth = { authz: { resource: 'report', action: 'read' } };
const units = { report: { read: procedure({ auth, handler }) } };
const router = defineRouter(units, { auth: { authorize } });
```

- `principal` is the session's state, so start sessions with `{ id, roles }` at its top level.
- A rule about a record reads the fourth argument, the validated `args`, and loads the record. What it
  leaves on `context.state` the handler can use.
- A question that needs no args belongs in `preAuthorize(context, principal, authz)`, asked before the
  payload is parsed.
- With `onError: 'deny'` a failing condition is a `403`. An `authorize` that throws is a `503`
  `undecided`, never a yes, and a client may retry it. That is what a session with no roles gets
  without its line above.
- Both are asked again while a feed or a `context.join` room lasts, and at once after
  `recheck({ subject })`. A hook is asked once, so keep rights out of hooks.

Checked over a real WebSocket: a `USER` session gets 403 on the guarded and on an undeclared
procedure, an `ADMIN` session passes the guarded one, and an anonymous caller gets 401.

`system/introspect` passes the policy too: without that line `client.load()` gets 403. A mounted
syncom unit declares no `authz`. Mount it as `{ ...unit, auth: { authorize: false } }`: its own `scopes`
and `authorizeWrite` decide, with the principal wrpc knows. The full service is in `node-websocket-realtime`.

## List endpoints: query plans

`isAllowed` per row does not scale. `planResources` turns the policy into a filter for the DAL. It needs
the `planner` option: without it the call rejects, under `onError: 'deny'` too.

```js
const { PlanKind } = require('@alexify/kerberos/planning');

const ATTRIBUTE = 'request.resource.attr.';
const RESOURCE_ID = 'request.resource.id';
const COMPARE = { eq: '$eq', ne: '$ne', lt: '$lt', le: '$lte', gt: '$gt', ge: '$gte' };
const MIRROR = { eq: 'eq', ne: 'ne', lt: 'gt', le: 'ge', gt: 'lt', ge: 'le' };
const LOGIC = { and: '$and', or: '$or' };

const postFilter = (reason) => {
  const error = new Error(`post-filter required: ${reason}`);
  error.code = 'ALX_ERR_POST_FILTER';
  return error;
};

const toField = ({ variable }) => {
  if (variable === RESOURCE_ID) return 'id';
  if (variable?.startsWith(ATTRIBUTE)) return variable.slice(ATTRIBUTE.length);
  throw postFilter('unsupported operand');
};

const toValue = (operand) => {
  if (operand.value === undefined || operand.value === null) throw postFilter('null comparison');
  return operand.value;
};

const toComparison = (operator, operands) => {
  const isVariableFirst = operands[0].variable !== undefined;
  const field = toField(isVariableFirst ? operands[0] : operands[1]);
  const value = toValue(isVariableFirst ? operands[1] : operands[0]);
  const name = isVariableFirst ? operator : MIRROR[operator];
  return { [field]: { [COMPARE[name]]: value } };
};

const toMembership = (operands) => {
  if (operands[0].variable !== undefined) return { [toField(operands[0])]: { $in: toValue(operands[1]) } };
  return { [toField(operands[1])]: { $eq: toValue(operands[0]) } };
};

const toFilter = (operand) => {
  if (!operand.expression) throw postFilter('bare operand');
  const { operator, operands } = operand.expression;
  if (operator === 'not') return { $nor: [toFilter(operands[0])] };
  if (operator === 'in') return toMembership(operands);
  if (COMPARE[operator]) return toComparison(operator, operands);
  if (!LOGIC[operator]) throw postFilter(operator);
  const parts = [];
  for (const item of operands) parts.push(toFilter(item));
  return { [LOGIC[operator]]: parts };
};

const planToFilter = (plan) => {
  if (plan.filter.kind === PlanKind.AlwaysAllowed) return {};
  if (plan.filter.kind === PlanKind.AlwaysDenied) return null;
  return toFilter(plan.filter.condition);
};
```

`null` means return nothing without a query. A plan is only as good as its conditions:

- MongoDB differs from JavaScript in two ways that can widen access. `{ a: { $eq: null } }` also
  matches a missing field, so null comparisons throw here. `$eq` also matches inside an array, so
  use `===` in policies only on scalar fields.
- A JavaScript function condition is `opaque` in the plan. Write conditions the planner must see as
  `{ $expr: "R.attr.ownerId === P.id" }` and load them with
  `deserializePolicy(policy, createSafeExprCodec({ jsep }))` of `/codec`. `jsep` is injected by the app.
- `opaque` and `relation` operands cannot become a filter. Fail, or fetch and post-filter with
  `checkResources`. `expandRelationOperands` turns a `relation` into a list of ids, and its lookup must
  return bare ids: `node-access-control` has the code.
- A plan inlines values derived from the principal. Keep it on the server.

## Errors

Every error has a `code` that starts with `ALX_ERR_`. Match on it, never on the message. What a condition,
a resolver or a driver threw is in `error.cause`.

| Class | Codes | Follows `onError` |
| --- | --- | --- |
| `KerberosConfigError` | `ALX_ERR_INVALID_OPTION`, `ALX_ERR_INVALID_ARGUMENT` | no, thrown where the mistake is |
| `KerberosValidationError` | `ALX_ERR_VALIDATION`, `ALX_ERR_SCHEMA_NOT_FOUND` | **no, always thrown** |
| `KerberosPolicyError` | `ALX_ERR_INVALID_POLICY`, `ALX_ERR_UNRESOLVED_DERIVED_ROLE` | no for a policy in code: thrown at construction |
| `KerberosPolicyError` | `ALX_ERR_ASYNC_CONDITION`, `ALX_ERR_CONDITION_FAILED` | yes |
| `KerberosCacheError` | `ALX_ERR_CACHE_READ`, `ALX_ERR_CACHE_TIMEOUT`, `ALX_ERR_UNAVAILABLE` | yes |
| `KerberosCodecError` | `ALX_ERR_CORRUPT_DOCUMENT` | yes |
| `KerberosExprError` | `ALX_ERR_EXPR_TYPE`, `ALX_ERR_EXPR_SYNTAX`, `ALX_ERR_EXPR_FORBIDDEN` | yes while a condition runs |
| `KerberosRelationsError` | `ALX_ERR_RELATION_TRUNCATED`, `ALX_ERR_RELATION_TIMEOUT`, `ALX_ERR_RELATION_LOOKUP` | yes in a check |

These are errors of the server. `ALX_ERR_VALIDATION` here means that the app built a wrong request, so an
error boundary maps codes to a 4xx only for its own classes (`error-handling`).

## Gotchas

- `onError` defaults to `'throw'`: a throwing condition rejects the call. Set `'deny'` in production
  so an evaluation error is a refusal. It does not cover malformed arguments.
- **`roles` must not be empty.** Refuse an account with no roles before the call, or give every account
  a base role. A visitor who is not signed in gets a role of your own, such as `anonymous`.
- A check needs `resource.id`. For an object that does not exist yet pass a placeholder:
  `{ kind: 'expense', id: 'new', attr: draft }`. Skip `checkResources` when the list is empty.
- Conditions are synchronous. Load the data first and pass it as an attribute, or use a relation.
- A `{ $expr }` must give a boolean, so compare explicitly (`R.attr.isPublic === true`), and nothing may
  stand beside it. A policy that holds one goes through `deserializePolicy` first. `undefined` is outside
  its allowlist: write `P.attr.tenantId && R.attr.tenantId === P.attr.tenantId`.
- No matching policy means deny, for an empty policy set too.
- A rule that names both `roles` and `derivedRoles` fires for either.
- Name matching is a glob by segment: `view:*` matches `view:public`, not `view` or `view:a:b`. `**`
  crosses segments, a bare `*` matches anything.
- Kinds are sanitized on both sides: `a-b` and `a_b` are one resource, and duplicates throw.
- A role policy is a filter: it denies every action it does not allow for that role, across kinds.
- Hooks must not mutate `ctx.args`. Return a replacement from `beforeRequest`. A throw is a veto.
- `resource.attr` holds what the conditions read. Load the record first, or the rule sees nothing.

## Testing

Write policies with fixtures in `KerberosTests` from `/tests`: principals, resources and expected
effects as data. Include one negative case per rule, and pin every rule that denies.

Related skills: `node-access-control`, `node-crypto-auth`, `js-contracts-schemas`
