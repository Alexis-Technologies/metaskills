# @alexify/protoarray

Schema-based serialization that stays JSON: objects travel as positional arrays, and a schema shared
by both sides maps each position back to its key. Version 3.1.0, tag `v3.1.0`, Node.js 18+, no
runtime dependencies. Needs metaschema 3.4+ where schemas are defined. A client that receives
snapshots needs protoarray alone.

| Entry | Holds |
| --- | --- |
| `@alexify/protoarray` | `Schema`, `encode`, `decode`, `stringify`, `parse`, `encodeEach`, `decodeEach`, errors |
| `/registry` | `SchemaRegistry`, envelopes with a schema id |
| `/resolve` | reading old payloads by name across a breaking change |
| `/evolve` | `compatible`, `baseline`, `restore` |
| `/stream` | `stringifyLines`, `parseLines`, `stringifyStream`, `parseStream`, `stringifyItems`, `parseItems` |
| `/binary` | `toBinary`, `fromBinary` |
| `/standalone` | `toSource`, `runtime`: generated code without the library |

## When to choose it

- High-volume payloads where repeated keys dominate: feeds, realtime events, large lists.
- Both ends deploy a shared schema, or the client fetches snapshots.

Not for public APIs, where consumers expect named keys, not for debugging-heavy low-volume endpoints,
and not as a validator: validation stays with metaschema. Measure the payload before adding it.

## API

```js
const { Schema } = require('@alexify/protoarray');
const { Schema: Definition } = require('@alexify/metaschema');

const definition = new Definition('User', { id: 'number', name: 'string', 'email?': 'string' });
const User = Schema.from(definition);

User.encode({ id: 1, name: 'Ada' }); // [1, 'Ada']
User.decode([1, 'Ada']); // { id: 1, name: 'Ada', email: null }
User.stringify({ id: 1, name: 'Ada' }); // '[1,"Ada"]'
User.parse('[1,"Ada"]'); // the object, the wire checked
```

The client builds the same codec from the snapshot, without metaschema:

```js
reply.send(User.snapshot);
const ClientUser = Schema.from(await response.json());
```

## With wrpc

wrpc 4.0 ships the official codec. Do not write one:

```js
const { protoarrayCodec } = require('@alexify/wrpc/protoarray');

const server = new Server({ router, codec: protoarrayCodec() });
const client = await WrpcClient.connect(url, { codec: protoarrayCodec() });
```

- The two ends negotiate it per connection. A client without it gets JSON.
- It needs no protoarray at run time. Inject it (`protoarrayCodec({ protoarray, binary })`) to type
  payloads by the metaschema `input` and `output` of a procedure, where a level sets
  `codec: { payloads: true }` and the client holds the same schemas.
- A typed payload arrives with every key of its schema, `null` where the value had none. Test
  `args.age === null || args.age === undefined`, not `'age' in args`.
- An application that negotiates WebSocket subprotocols itself never sees the codec's tokens.
- With `binary` a Node.js client below 4.2.1 compresses nothing, whatever its `compression` says.

## Binary wire

`toBinary(User, value)` writes a string past 21 characters as UTF-16. `Schema.from(definition,
{ strings: 'utf8' })` halves long ASCII (uuids, URLs, English) and is the writer's choice alone: every
reader since 2.1 reads both. Leave the default for Chinese, Japanese, Korean or Thai text.
`intern`, `delta` and layouts other than rows have no binary form (`ALX_ERR_NO_BINARY_FORM`).

## Evolution rules

1. **A position is forever.** Append. Never insert, reorder or delete. Renaming is free.
2. A new field is optional, has a `default`, or is `json`.
3. Retire a field by keeping its slot and making it optional.
4. Safe type changes: required to optional, appending to an `enum` or `flags`. Adding or changing
   `decimals` is breaking.
5. Deploy decoders before encoders when appending enum values or union branches.
6. `delta` and `intern` change the wire of what they name.
7. Whether a reference travels as a record or an id is part of the wire.
8. **An `Entity` id is the last field.** A field appended to an entity takes the position of the id.
   Declare the id in the definition (`userId: '?string'`) and append after it.

A breaking change goes through `/resolve`, which reads old payloads by name.

## Gotchas

- **`encode` trusts its input.** `User.encode({ id: 'x', name: 'Ada' })` gives `['x', 'Ada']`. Check
  values with `User.source.check` before encoding where a producer can be wrong.
- `decode` checks by default and throws `DecodeError` with `code` (`ALX_ERR_DECODE_TYPE`,
  `ALX_ERR_DECODE_STRUCTURE`), `path`, `schema`, `id` and `offset`. The last two are `undefined` where
  they do not apply: test the value, not the key.
- Since 3.0 every code is `ALX_ERR_*` and the error classes take `(message, { code, path, cause })`. A
  standalone module of the `inline` runtime written by 2.x still throws the old codes: compile it again.
- **A reordered definition decodes silently into the wrong keys** when the types still fit, as they
  do for two strings. Add a test that pins `User.toString()`, the canonical form, or use `/evolve`.
- A decoded object always carries every key, with `null` for what was missing.
- A definition metaschema refuses throws metaschema's `SchemaDefinitionError`. It is not an
  `instanceof` protoarray's class. Compare `name` and `code`.

Related skills: `js-contracts-schemas`, `node-websocket-realtime`
