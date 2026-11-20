## Optional values: `Optional` and `optional(schema)`

An optional value begins with a one-byte presence flag. A zero flag represents
`null`; a nonzero flag is followed by the encoded value. `optional(schema)`
is the factory and `Optional` is the class form. The encoded size is one byte
for `null`, or one byte plus the wrapped value's size; it is variable-size.

```ts
import { Optional, optional, str } from '@sherlockdoyle/struct.ts';

const note = optional(str);
const noteByClass = new Optional(str);
const present = note.pack('ok');
const absent = note.pack(null);
```

**Byte layout:** Present `"ok"` is `[01][02 00 00 00][6f 6b]`; `null` is
`[00]`.

## Custom fixed-width schemas: `custom(...)`

`custom(size, writeFn, readFn)` creates a fixed-width schema. The callbacks
receive the cursor at the value's starting offset. The wrapper advances the
cursor by `size` after each write or read, so callbacks should access the
current offset without advancing it themselves.

```ts
import { custom, struct } from '@sherlockdoyle/struct.ts';

const hexWord = custom<number, string>(
  2,
  (cursor, value) => cursor.view.setUint16(cursor.offset, value, true),
  cursor => cursor.view.getUint16(cursor.offset, true).toString(16),
);

const packet = struct({
  value: hexWord,
});

const input = { value: 0x1234 };
const output = packet.unpack(packet.pack(input));
// output === { value: '1234' }
```

**Byte layout:** `hexWord` is fixed-size and occupies two bytes:
`[value:u16 LE]` (`0x1234` is `34 12`).

`custom` is the public factory. The implementation class backing it is
internal. Every custom schema has the fixed size supplied to `custom`.

## Built-in values: `datetime` and `uuid`

- `datetime` encodes a `Date` as an 8-byte little-endian float containing
  milliseconds since the Unix epoch.
- `uuid` encodes a UUID string as 16 bytes and unpacks it in lowercase,
  hyphenated form.

```ts
import { datetime, struct, uuid } from '@sherlockdoyle/struct.ts';

const record = struct({
  when: datetime,
  id: uuid,
});

const input = { when: new Date('2024-01-02T03:04:05.000Z'), id: '123E4567-e89B-12d3-A456-426614174000' };
const output = record.unpack(record.pack(input));
// output === {
//   id: '123e4567-e89b-12d3-a456-426614174000',
//   when: new Date(1704164645000),
// }
```

**Byte layout:** This record is fixed-size. Object fields are alphabetical:
`[id:16 UUID bytes][when:f64 LE milliseconds]` (24 bytes total).

Both are reusable schema instances.

## Recursive schemas: `LazySchema` and `lazy(...)`

`lazy(() => schema)` defers schema creation until the first read, write, size,
or skip operation, then caches the created schema. It allows recursive
definitions such as trees and linked structures. Explicitly specify the type
for recursive schemas.

```ts
import { array, LazySchema, lazy, struct, u8, type Schema } from '@sherlockdoyle/struct.ts';

interface Tree {
  value: number;
  children: Tree[];
}
const tree: Schema<Tree> = struct({
  value: u8,
  children: array(lazy(() => tree)),
});
const treeByClass = new LazySchema(() => tree);

const input = { value: 1, children: [{ value: 2, children: [] }] };
const output = tree.unpack(tree.pack(input));
// output === { value: 1, children: [{ value: 2, children: [] }] }
```

**Byte layout:** Object fields are alphabetical. Each tree node is
`[children count:u32 LE][child nodes...][value:u8]`; the tree is variable-size.

Recursive values must be finite for packing, reading, and sizing to complete. The library does not validate looped data.
`LazySchema(schemaFn)` is the class form of `lazy(schemaFn)` and adopts the
wrapped schema's size behavior.