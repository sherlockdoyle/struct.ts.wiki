## Structs: `Struct`, `PartialStruct`, and `struct(...)`

`struct(definition)` builds a record schema from schema instances, built-in
schema names, nested objects, or arrays of schemas. For an object definition,
fields are written in alphabetical field-name order. For an ordered
definition, fields are written in the listed order. A struct is fixed-size
when all of its fields are fixed-size:

```ts
import { Pad, pad, Struct, struct, u16, u8 } from '@sherlockdoyle/struct.ts';

const header = struct([
  ['kind', u8],
  [null, pad(2)],
  ['length', u16],
]);
const headerByClass = new Struct([
  ['kind', u8],
  [null, new Pad(2)],
  ['length', u16],
]);

const input = { kind: 7, length: 2048 };
const output = header.unpack(header.pack(input));
// output === { kind: 7, length: 2048 }
```

**Byte layout:** This struct is fixed-size:
`[kind:u8][reserved:2 bytes][length:u16 LE]` (5 bytes total).

An ordered definition is a list of `[fieldName, schema]` entries. Use
`[null, pad(size)]` for unnamed reserved bytes. The `Struct` class accepts the
resolved field list directly; `struct` is generally the more convenient,
type-inferred API.

```ts
import { str, struct, u8 } from '@sherlockdoyle/struct.ts';

const record = struct({
  id: u8,
  label: str,
});

const input = { id: 42, label: 'ok' };
const output = record.unpack(record.pack(input));
// output === { id: 42, label: 'ok' }
```

**Byte layout:** Object fields are alphabetical:
`[id:u8][label length:u32 LE][label UTF-8]`. This struct is variable-size
because `label` is variable-size.

`struct(definition, true)` creates a `PartialStruct`. Its `set(cursorOrBuffer,
values)` method writes only supplied fixed-width fields and skips the others,
leaving their bytes untouched. Variable-width fields cannot be omitted from a
partial update. `PartialStruct` is also available as a class. This is useful
when updating a subset of a record while preserving the rest of the binary
layout.

```ts
import { PartialStruct, struct, u8, u16 } from '@sherlockdoyle/struct.ts';

const frame = struct([
  ['tag', u8],
  ['count', u16],
  ['checksum', u8],
], true);
const frameByClass = new PartialStruct([
  ['tag', u8],
  ['count', u16],
  ['checksum', u8],
]);

const bytes = frame.pack({ tag: 9, count: 100, checksum: 5 });
frame.set(bytes, { checksum: 7 });
// bytes now hold { tag: 9, count: 100, checksum: 7 }
// other fields are preserved
```

**Byte layout:** The frame has fixed layout
`[tag:u8][count:u16 LE][checksum:u8]` (4 bytes). `PartialStruct` and
`struct(definition, true)` provide the same partial-update behavior.

## Padding: `Pad` and `pad(size)`

Padding is a fixed-size schema that reserves a fixed number of bytes. Writing, reading and skipping advance over the bytes without touching them. Use `pad(size)` as a named schema or
`[null, pad(size)]` in an ordered struct definition when the padding should
not appear in the decoded object.

```ts
import { Pad, pad, struct, u8 } from '@sherlockdoyle/struct.ts';

const reserved = pad(2);
const reservedByClass = new Pad(2);
const header = struct([
  ['kind', u8],
  [null, reserved],
]);
const input = { kind: 7 };
const output = header.unpack(header.pack(input));
```

**Byte layout:** `[kind:u8][reserved:2 bytes]`.

## Concatenation: `Concat` and `concat(...)`

`concat(...schemas)` writes multiple struct-like schemas sequentially and
merges their decoded objects. `Concat` is the class form. Use it when separate
schema definitions describe adjacent portions of one record. Its size is fixed
only when all component schemas are fixed-size.

```ts
import { concat, Concat, struct, str, u8 } from '@sherlockdoyle/struct.ts';

const identity = struct({ kind: u8 });
const details = struct({ name: str });
const record = concat(identity, details);
const recordByClass = new Concat([identity, details]);
const input = { kind: 7, name: 'Ada' };
const output = record.unpack(record.pack(input));
```

**Byte layout:** `[kind:u8][name length:u32 LE][name UTF-8]`; this
concatenation is variable-size because `details` contains a string.

For fixed sequences, see [collections](Collections). For packed flags and
alternative layouts, see [bitfields and unions](Bitfields-and-Unions).