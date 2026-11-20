## `Schema<TIn, TOut>`

`Schema` is the abstract base class for serializers. `TIn` is the value accepted
by `write` and `pack`; `TOut` is the value returned by `read` and `unpack`.
`TOut` defaults to `TIn`.

Every schema implements:

- `pack(value)` — allocate an exact-size `ArrayBuffer` and serialize a value.
- `unpack(buffer)` — read a value from the start of a packed buffer.
- `write(cursor, value)` and `read(cursor)` — serialize or deserialize at the
  cursor's current offset.
- `getSize(value)` — compute the number of bytes needed for that value.
- `skip(cursor)` — advance over an encoded value without decoding it.

The low-level methods are useful for composing schemas and walking a larger
buffer. `pack` uses `getSize` to allocate before writing.

## `StructBuffer<T>` and inferred types

`StructBuffer<T>` is an `ArrayBuffer` branded with its input type. `pack` returns
this type and `unpack` accepts it, providing compile-time protection against
passing a buffer packed for an unrelated schema. The brand is erased at
runtime; the buffer is still a normal `ArrayBuffer`.

- `InferSchemaIn<T>` extracts the input type from a schema.
- `InferSchemaOut<T>` extracts the output type from a schema.

For example:

```ts
import { InferSchemaIn, InferSchemaOut, u64 } from '@sherlockdoyle/struct.ts';

type Input = InferSchemaIn<typeof u64>;   // number | bigint
type Output = InferSchemaOut<typeof u64>; // bigint
```

## Example: pack and unpack a record

```ts
import { str, struct, u8, u16 } from '@sherlockdoyle/struct.ts';

const packet = struct({
  version: u8,
  length: u16,
  name: str,
});

const input = { version: 2, length: 11, name: 'hello' };
const packed = packet.pack(input);
const output = packet.unpack(packed);

// packed is an ArrayBuffer (size = 1 + 2 + 4 + 5 = 12 bytes)
// output === { version: 2, length: 11, name: 'hello' }
```

**Byte layout:** Object fields are alphabetical:
`[length:u16 LE][name length:u32 LE][hello UTF-8][version:u8]` (12 bytes
total). The `length` field's value (`11`) is data; the string prefix is the
UTF-8 byte length (`5`).

## `cursor(bufferLike, offset?)`

Creates a cursor for low-level operations. `bufferLike` accepts an
`ArrayBuffer` or an object with an `ArrayBuffer` `buffer` property, such as a
`Uint8Array` or `DataView`. The optional offset defaults to zero.

```ts
import { cursor, str, u8 } from '@sherlockdoyle/struct.ts';

const bytes = new ArrayBuffer(16);
const c = cursor(bytes);
u8.write(c, 7);
str.write(c, 'value');

const reader = cursor(bytes);
const first = u8.read(reader);
const text = str.read(reader);
```

**Byte layout:** `[07][05 00 00 00][76 61 6c 75 65]`; the string's prefix
stores its five UTF-8 bytes.

Cursor operations mutate `offset`. Keep the cursor at the start of the intended
value, and ensure the buffer contains enough bytes for each operation.

## Fixed-size versus variable-size schemas

Numeric and boolean primitives, `bytes(size)`, enums, `pad(size)`, bitfields,
unions, and custom schemas have a size independent of the value; `datetime`
and `uuid` are fixed at 8 and 16 bytes. Fixed-length arrays, tuples, structs,
and concatenations are fixed-size when all their member schemas are fixed-size.
Strings, C strings, buffers, maps, default length-prefixed arrays, and
optionals can have value-dependent sizes. `skip` follows encoded lengths for
variable-size values.

See [primitive schemas](Primitive-Schemas),
[bytes and strings](Bytes-and-Strings), and
[structs and tuples](Structs-and-Tuples) for their wire layouts.
