## Pack and unpack complete values

Define a schema once, then use `pack` to allocate and write a buffer and
`unpack` to read a value from the start of that buffer.

```ts
import { str, struct, u16 } from '@sherlockdoyle/struct.ts';

const user = struct({
  id: u16,
  name: str,
});

const input = { id: 42, name: 'Ada' };
const packed = user.pack(input);
const output = user.unpack(packed);
// output is { id: 42, name: 'Ada' }
```

**Byte layout:** `[id:u16 LE][name length:u32 LE][name UTF-8]`; for this input
that is `[2a 00][03 00 00 00][41 64 61]` (9 bytes).

`pack` returns an `ArrayBuffer` branded with the schema's input type.
`unpack` reads from offset zero. For details about inferred input and output
types, see [schema core](Schema-Core).

## Compose a typical record

Use fixed-width schemas for fields with known sizes, `tuple` for a fixed
sequence, `array` for a collection, and `optional` for a nullable value.

```ts
import {
  array, optional, str, struct, tuple, u16, u32,
} from '@sherlockdoyle/struct.ts';

const message = struct({
  id: u32,
  coordinates: tuple(u16, u16),
  labels: array(str),
  note: optional(str),
});

const input = {
  id: 7,
  coordinates: [12, 34],
  labels: ['new', 'priority'],
  note: null,
};

const output = message.unpack(message.pack(input));
```

**Byte layout:** In alphabetical field order:
`[coordinates:u16 LE × 2][id:u32 LE][labels count:u32 LE][each label as length:u32 LE + UTF-8][note presence:1]`.
The note is `null`, so its flag is `00`; the record is variable-size.

In an object-form `struct`, fields are serialized alphabetically by field
name. For an exact field order, use an ordered struct definition as described
in [structs and layouts](Structs-and-Tuples).

## Get a value's encoded size

`getSize(value)` reports the number of bytes required to encode that value.
`pack` uses it to allocate the output buffer.

```ts
import { str, struct, u16 } from '@sherlockdoyle/struct.ts';

const message = struct({
  id: u16,
  name: str,
});
const input = { id: 42, name: 'Ada' };
const size = message.getSize(input);
const packed = message.pack(input);
// size === packed.byteLength
```

The buffer has the layout described in the preceding example; its total size
depends on the label strings and whether the optional note is present.

## Read and write at a cursor

Use `write` and `read` when values are laid out consecutively in a larger
buffer. Both operations advance the cursor's offset.

```ts
import { cursor, str, u8 } from '@sherlockdoyle/struct.ts';

const buffer = new ArrayBuffer(16);
const writer = cursor(buffer);
u8.write(writer, 7);
str.write(writer, 'hello');

const reader = cursor(buffer);
const kind = u8.read(reader);
const label = str.read(reader);
// kind === 7; label === 'hello'
```

**Byte layout:** The written portion is `[07][05 00 00 00][68 65 6c 6c 6f]`;
the remaining bytes in the 16-byte buffer are unused.

`cursor(bufferLike, offset?)` also accepts an `ArrayBuffer` view, such as a
`Uint8Array` or `DataView`. See [schema core](Schema-Core) for cursor details
and `skip`.

## Skip a value without decoding it

`skip(cursor)` advances past one encoded value. This is useful when scanning a
buffer and only some fields are needed.

```ts
import { cursor, str, u8 } from '@sherlockdoyle/struct.ts';

const buffer = new ArrayBuffer(16);
const writer = cursor(buffer);
u8.write(writer, 7);
str.write(writer, 'hello');

const reader = cursor(buffer);
u8.skip(reader);
const label = str.read(reader);
```

The layout is the same `[u8][length:u32 LE][UTF-8 bytes]` sequence as the
preceding cursor example; `skip` advances over the `u8` without decoding it.

The cursor must point to the start of the value being skipped, and the buffer
must contain a complete encoded value.

## Update fixed-width fields in place

Create a partial struct with `struct(definition, true)` to update selected
fixed-width fields in an existing buffer. Omitted fields are left unchanged;
variable-width fields cannot be omitted.

```ts
import { struct, u8, u16 } from '@sherlockdoyle/struct.ts';

const frame = struct({ tag: u8, count: u16 }, true);
const packed = frame.pack({ tag: 1, count: 10 });
frame.set(packed, { count: 11 });
```

**Byte layout:** The struct uses fixed layout `[count:u16 LE][tag:u8]`
(3 bytes; object fields are alphabetical). The update changes only the first
two bytes and preserves the tag.

See [structs and layouts](Structs-and-Tuples) for the full partial-update
behavior.