| Export | Size | Layout | Decoded value |
| --- | --- | --- | --- |
| `Bytes(size)` / `bytes(size)` | Fixed: `size` bytes | Exactly `size` bytes, no prefix | `Uint8Array` view |
| `Str` / `str` | Variable | 4-byte little-endian UTF-8 byte length, then UTF-8 | `string` |
| `CStr` / `cstr` | Variable | UTF-8 bytes followed by a zero-byte terminator | `string` |
| `Buffer` / `buf` | Variable | 4-byte little-endian byte length, then bytes | `Uint8Array` view |

```ts
import { buf, bytes, cstr, str, struct } from '@sherlockdoyle/struct.ts';

const header = struct({
  tag: bytes(4),
  label: str,
  name: cstr,
  payload: buf,
});

const input = {
  tag: new Uint8Array([0x41, 0x42, 0x43, 0x44]),
  label: 'hi',
  name: 'ok',
  payload: new Uint8Array([0xaa, 0xbb]),
};

const output = header.unpack(header.pack(input));
// output === {
//   tag: Uint8Array([0x41, 0x42, 0x43, 0x44]),
//   label: 'hi',
//   name: 'ok',
//   payload: Uint8Array([0xaa, 0xbb]),
// }
```

**Byte layout:** Object fields are alphabetical:  
`[label length:u32 LE][label UTF-8][name UTF-8][00][payload length:u32 LE][payload bytes][tag:4 bytes]`.  
For this input: `[02 00 00 00][68 69][6f 6b 00][02 00 00 00][aa bb][41 42 43 44]`.

`bytes(size)` has fixed width. It writes the bytes supplied and reads a
subarray view of the packed buffer. `buf` is length-prefixed and also returns a
view into the buffer rather than copying the bytes.

`str` stores the UTF-8 byte count, not the JavaScript string's UTF-16 code-unit
count. `cstr` cannot represent an embedded zero byte because that byte ends
the string.

No validation is performed: passing a `cstr` value containing an embedded
`\0`, a `buf` value whose bytes are not compatible with the current offset, or
a mismatched `bytes(size)` length produces undefined behavior. Use the
corresponding classes (`Bytes`, `Str`, `CStr`, and `Buffer`) when constructing
schemas directly. `Bytes` takes the fixed size in its constructor; the other
three classes need no arguments. The lowercase `str`, `cstr`, and `buf`
exports are reusable instances.

The class and factory forms are equivalent:

```ts
import { Bytes, bytes, Buffer, buf, CStr, cstr, Str, str } from '@sherlockdoyle/struct.ts';

const fixedBytes = bytes(4);
const fixedBytesByClass = new Bytes(4);
const text = str;
const textByClass = new Str();
const zeroTerminated = cstr;
const zeroTerminatedByClass = new CStr();
const payload = buf;
const payloadByClass = new Buffer();
```

`Bytes(4)` and `bytes(4)` are fixed-size; the other three schemas are
variable-size because their encoded length depends on the value. Their
layouts are `[4 bytes]`, `[length:u32 LE][UTF-8]`,
`[UTF-8][00]`, and `[length:u32 LE][bytes]`, respectively.
