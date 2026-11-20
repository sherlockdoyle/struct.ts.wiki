## Bitfields: `Bitfield`, `bitfield(...)`, and `bitset(...)`

`bitfield(definition)` packs fields into consecutive bits, least-significant
bit first. Named fields can be booleans or signed and unsigned integers.
Positive integer widths from 1 through 32 describe unsigned values; negative
widths from -1 through -32 describe signed values. `Bool` fields consume one
bit. `[null, width]` reserves unnamed bits.

```ts
import { Bitfield, bitfield, bitset, bool, struct } from '@sherlockdoyle/struct.ts';

const fields = [
  ['active', bool],
  ['mode', 3],
  ['delta', -5],
  [null, 2],
] as const;
const header = bitfield(fields);
const headerByClass = new Bitfield(fields);

const permissions = bitset('read', 'write', 'execute');

const packet = struct({
  flags: header,
  access: permissions,
});

const input = { flags: { active: true, mode: 3, delta: -5 }, access: { read: true, write: false, execute: true } };
const output = packet.unpack(packet.pack(input));
// output === { flags: { active: true, mode: 3, delta: -5 }, access: { read: true, write: false, execute: true } }
```

**Byte layout:** `permissions` is fixed-size `[read:1 bit][write:1 bit][execute:1 bit]`
in one byte. `flags` has 11 declared bits rounded up to two bytes:
`[active:1][mode:3][delta:5][reserved:2]`, packed least-significant-bit first.
The parent object's alphabetical field order is `[access:1][flags:2]`.

`bitset(...names)` is shorthand for a bitfield containing one boolean bit for
each name. `Bitfield` is the class form for explicitly constructing a
bitfield; bitfields and bitsets always have a fixed number of bytes.

## Fixed-size overlays: `Union` and `union(...)`

`union({ name: fixedSchema, ... })` overlays fixed-size schemas at the same
starting byte. Packing accepts one active key, for example
`{ narrow: 0x1234 }`. Unpacking decodes the same bytes with every alternative
and returns an object containing all alternatives. The union's width is the
largest alternative's width. `Union` is the class form.

```ts
import { struct, u8, u16, Union, union } from '@sherlockdoyle/struct.ts';

const value = union({
  byte: u8,
  word: u16,
});
const valueByClass = new Union({ byte: u8, word: u16 });

const input = { word: 0x1234 };
const packed = value.pack(input);
const output = value.unpack(packed);
// output === { byte: 0x34, word: 0x1234 }
```

**Byte layout:** A union is fixed-size, with the largest member's width. This
one is two bytes: `[word:u16 LE]`; the byte alternative reads the first byte
from the same overlay.

Every member must be fixed-size, and the alternative chosen for writing must
fit the overlay layout. `new Union(schemas)` is the class form of
`union(schemas)`.

## Discriminated alternatives: `TaggedUnion` and `taggedUnion(...)`

`taggedUnion({ name: schema, ... })` writes a discriminator followed by the
selected schema's value. Input and output values have the form
`{ type, value }`. Unlike `union`, tagged alternatives can have different or
variable sizes.

```ts
import { TaggedUnion, taggedUnion, u8, u16 } from '@sherlockdoyle/struct.ts';

const kind = taggedUnion({
  byte: u8,
  word: u16,
});
const kindByClass = new TaggedUnion({ byte: u8, word: u16 });

const input = { type: 'word', value: 0x1234 };
const output = kind.unpack(kind.pack(input));
// output === { type: 'word', value: 0x1234 }
```

**Byte layout:** The discriminator is a one-byte enum (`word` has sorted index
`1`), followed by the chosen payload: `[type:1][value:u16 LE]` for this input.
Tagged unions are variable-size when alternatives have different or
value-dependent widths.

The discriminator is an enum of the alternative names. Its width follows the
enum size rules documented in [collections](Collections). `TaggedUnion` is
the class form of `taggedUnion(...)`.