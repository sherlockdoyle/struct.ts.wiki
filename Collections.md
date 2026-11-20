Collections group values using element schemas. Use arrays for repeated
elements, tuples for a fixed ordered sequence of potentially different
schemas, and maps for key/value entries.

## Enums: `Enum` and `enum_(...)`

`enum_(...values)` and `new Enum(values)` encode one of a set of values by its
index in the sorted value list. The index width is 1 byte for up to 255
values, 2 bytes for up to 65,535, and 4 bytes otherwise.

```ts
import { Enum, enum_ } from '@sherlockdoyle/struct.ts';

const color = enum_('blue', 'green', 'red');
const colorByClass = new Enum(['blue', 'green', 'red']);
const input = 'red';
const output = color.unpack(color.pack(input));
// output === 'red'
```

**Byte layout:** Enums are fixed-size. This three-value enum is one byte:
`[sorted value index:1]` (`red` has index `2`, so it encodes as `02`).

## Arrays: `Array_`, `BoolArray`, and `array(schema, len?)`

The default array form has a 4-byte little-endian element-count prefix.
`Array_(schema)` serializes each item with the supplied schema. `array(schema)`
is the convenience factory for the same behavior and selects `BoolArray` when
passed a `Bool` schema.

Pass a second argument to omit the count prefix and store a fixed number of
items instead: `array(schema, len)` and `array(bool, len)`. This is useful when
a protocol defines an exact field length.

`BoolArray` stores booleans as a bit mask: the first item is the least
significant bit of the first data byte. Its total size is
`4 + ceil(itemCount / 8)` bytes for length-prefixed values, and
`ceil(itemCount / 8)` bytes when `len` is provided. The last byte may have
unused high bits. A `BoolArray` with a specified `len` is fixed-size.

```ts
import { Array_, array, BoolArray, bool, enum_, struct, u16 } from '@sherlockdoyle/struct.ts';

const flags = array(bool); // bit-packed boolean[] with a 4-byte count prefix
const ids = array(u16);    // uint16[] with one schema value per item
const channels = array(u16, 4); // exactly 4 uint16 values, no prefix
const mask = array(bool, 12);   // exactly 12 bits, no prefix
const idsByClass = new Array_(u16);
const channelsByClass = new Array_(u16, 4);
const flagsByClass = new BoolArray();
const maskByClass = new BoolArray(12);
const mode = enum_('read', 'write', 'exec');
const packet = struct({
  enabled: array(bool),
  ids: array(u16, 3),
  mode: mode,
});

const input = {
  enabled: [true, false, true],
  ids: [10, 20, 30],
  mode: 'write',
};

const output = packet.unpack(packet.pack(input));
// output === { enabled: [true, false, true], ids: [10, 20, 30], mode: 'write' }
```

**Byte layout:** `enabled` is `[count:u32 LE][bit mask]`, or
`[03 00 00 00][05]` here (the first item is the least-significant bit).
The standalone `ids` schema is `[count:u32 LE][10:u16 LE][20:u16 LE][30:u16 LE]`;
the `packet.ids` field uses `array(u16, 3)`, so it encodes the three values
without a count. Fixed arrays omit the count and are fixed-size when their
element schema is fixed-size. The three-value `mode` enum is one byte.

`new Array_(schema, len?)` and `new BoolArray(len?)` are the class forms of
`array(schema, len?)`; `array(bool, len?)` selects `BoolArray`.

## Tuples: `Tuple` and `tuple(...)`

Tuples are fixed sequences of schemas with a corresponding TypeScript tuple
value. They have no count prefix. `tuple(schema1, schema2, ...)` is the
factory; `new Tuple([schema1, schema2, ...])` is the class form.

```ts
import { str, Tuple, tuple, u16 } from '@sherlockdoyle/struct.ts';

const location = tuple(u16, u16, str);
const locationByClass = new Tuple([u16, u16, str]);
const input: [number, number, string] = [12, 34, 'north'];
const output = location.unpack(location.pack(input));
// output === [12, 34, 'north']
```

**Byte layout:** Tuples have no count prefix:
`[12:u16 LE][34:u16 LE][string length:u32 LE][north UTF-8]`. This tuple's size
depends on the string; a tuple whose schemas are all fixed-size is fixed-size.

An array of schemas nested inside a `struct` definition also describes a fixed
tuple; it is not a variable-length array. For named fields and record layouts,
see [structs and layouts](Structs-and-Tuples).

## Maps: `Map_` and `map(keySchema, valueSchema)`

Maps have a 4-byte little-endian entry-count prefix. Each entry is encoded as
its key followed by its value, using the provided schemas. `Map_` is the
class form; `map` is the factory.

```ts
import { Map_, map, str, u32 } from '@sherlockdoyle/struct.ts';

const scores = map(str, u32);
const scoresByClass = new Map_(str, u32);
const input = new Map([['Ada', 42], ['Lin', 99]]);
const output = scores.unpack(scores.pack(input));
// output === new Map([['Ada', 42], ['Lin', 99]])
```

**Byte layout:** Maps are variable-size: `[entry count:u32 LE]`, followed by
each `[key][value]` pair. This input is
`[02 00 00 00][03 00 00 00][Ada UTF-8][42:u32 LE][03 00 00 00][Lin UTF-8][99:u32 LE]`.
`Map_(keySchema, valueSchema)` is the class form of `map(...)`.