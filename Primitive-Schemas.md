Every schema in this table is fixed-size. The lowercase exports are reusable
singleton schemas; the uppercase exports are classes that construct equivalent
schemas.

| Schema | Width | Input and output |
| --- | ---: | --- |
| `bool` / `Bool` | 1 byte | `boolean` |
| `u8` / `U8` | 1 byte | unsigned 8-bit `number` |
| `u16` / `U16` | 2 bytes | unsigned 16-bit `number` |
| `u32` / `U32` | 4 bytes | unsigned 32-bit `number` |
| `u64` / `U64` | 8 bytes | input `number \| bigint`, output `bigint` |
| `i8` / `I8` | 1 byte | signed 8-bit `number` |
| `i16` / `I16` | 2 bytes | signed 16-bit `number` |
| `i32` / `I32` | 4 bytes | signed 32-bit `number` |
| `i64` / `I64` | 8 bytes | input `number \| bigint`, output `bigint` |
| `f16` / `F16` | 2 bytes | half-precision `number` |
| `f32` / `F32` | 4 bytes | single-precision `number` |
| `f64` / `F64` | 8 bytes | double-precision `number` |

Multi-byte integer and floating-point values are little-endian by default.
`U16`, `U32`, `U64`, `I16`, `I32`, `I64`, `F16`, `F32`, and `F64` accept
`false` in their constructor to use big-endian byte order. One-byte values
have no endianness setting.

```ts
import { Bool, bool, i8, I8, i16, struct, u16 } from '@sherlockdoyle/struct.ts';

const signedByte = i8;
const signedByteByClass = new I8();
const enabledByClass = new Bool();
const signedByteBytes = signedByte.pack(-42);
const signedByteBytesByClass = signedByteByClass.pack(-42);

const packet = struct({
  enabled: bool,
  value: u16,
  signed: i16,
});

const input = {
  enabled: true,
  value: 0x1234,
  signed: -42,
};

const output = packet.unpack(packet.pack(input));
// output === { enabled: true, value: 0x1234, signed: -42 }
```

**Byte layout:** Object fields are alphabetical:  
`[enabled:1][signed:i16 LE][value:u16 LE]` (5 bytes total).  
`i8.pack(-42)` and `new I8().pack(-42)` both encode one fixed byte (`d6`);  
`bool` and `new Bool()` are equivalent one-byte schemas. Multi-byte numbers use little-endian order by default.

Integer writes use the corresponding `DataView` behavior for values outside
the representable range. For 64-bit values, use `bigint` when preserving the
full range matters; converting an imprecise `number` to `bigint` cannot recover
lost precision.

See [bytes and strings](Bytes-and-Strings) for non-numeric primitive data and
[bitfields](Bitfields-and-Unions) for packed boolean and integer fields.
