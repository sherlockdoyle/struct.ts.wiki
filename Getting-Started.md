# Getting started

## Install

```sh
npm install @sherlockdoyle/struct.ts
```

The package requires Node.js 22 or newer.

## Define and use a schema

```ts
import { bool, str, struct, u32 } from '@sherlockdoyle/struct.ts';

const packet = struct({
  id: u32,
  active: bool,
  name: str,
});

const input = { id: 42, active: true, name: 'Ada' };
const packed = packet.pack(input); // serialized in alphabetical order [active][id][name]
const output = packet.unpack(packed);
// output === { id: 42, active: true, name: 'Ada' }
```

**Byte layout:** The alphabetically ordered fields are
`[active:1][id:u32 LE][name length:u32 LE][name UTF-8]`. For the example:
`[01][2a 00 00 00][03 00 00 00][41 64 61]`.

Fields in an object-form `struct` definition are serialized in alphabetical
field-name order. Use an ordered definition when the wire layout must follow a
specific sequence:

```ts
import { pad, struct, u16, u8 } from '@sherlockdoyle/struct.ts';

const header = struct([
  ['kind', u8],
  [null, pad(2)],
  ['length', u16],
]);

const input = { kind: 7, length: 2048 };
const output = header.unpack(header.pack(input));
// output === { kind: 7, length: 2048 }
```

**Byte layout:** `[kind:u8][reserved:2 bytes][length:u16 LE]` (5 bytes).

Definitions can also use built-in schema names such as `'u32'` and `'str'`.
Nested objects create nested structs. Arrays of schemas used in a struct
definition are fixed tuples; use `array(schema)` for a length-prefixed array or
`array(schema, len)` when the field is always exactly `len` entries wide.

## Static types and schema composition

TypeScript infers input and output types from schemas. Most schemas have the
same input and output type, but some transform values: `u64` accepts
`number | bigint` and returns `bigint`, for example. Use
`InferSchemaIn<typeof schema>` and `InferSchemaOut<typeof schema>` to extract
these types explicitly.

Common combinations:

```ts
import { array, optional, str, struct, tuple, u16 } from '@sherlockdoyle/struct.ts';

const record = struct({
  location: tuple(u16, u16),
  labels: array(str),
  note: optional(str),
});
```

**Byte layout:** `[labels count:u32 LE][each label as length:u32 LE + UTF-8][location:u16 LE × 2][note presence:1 and optional string if present]`.
The composed schema is variable-size because it contains strings and an
optional value.

See [schema core](Schema-Core) for the read/write lifecycle and
[collections](Collections) for variable-length arrays.
