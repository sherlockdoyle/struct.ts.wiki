# Features and comparisons

## What struct.ts is for

`struct.ts` defines typed schemas for encoding values into binary buffers and
decoding them back. Use it when your application needs to describe a byte
layout, work with an existing binary format, or define its own compact format.

Its main features are:

- TypeScript input and output types inferred from schemas.
- Composable schemas for numbers, strings, byte sequences, records, arrays,
  maps, tuples, bitfields, and unions.
- Control over field order, fixed or length-prefixed data, endianness, padding,
  and custom fixed-width codecs.
- `pack` and `unpack` for complete values, plus cursor-based operations for
  working inside a larger buffer.
- No runtime validation of values or decoded input. Inputs must satisfy the
  schema contract, and bytes must be well-formed for the schema being read.

## Library comparisons

### `struct.ts`

Typed schema-driven binary serialization with low-level layout control.

**Pros**
- Full TypeScript input/output type inference directly from schemas.
- Broad built-in type set: `bool`, `u8`–`u64`, `i8`–`i64`, `f16`/`f32`/`f64`,
  length-prefixed (`str`) and null-terminated (`cstr`) strings, `bytes`/`buf`,
  bit-packed `bool` arrays, `map`, `tuple`, `enum_`, `optional`, `bitfield`/`bitset`,
  `union`/`taggedUnion`, `pad`, `datetime`, `uuid`, `lazy`, and `custom` codecs.
- Per-field endianness, ordered/unordered structs, partial structs with
  in-place `set`, and a zero-allocation `cursor` API (`read`, `write`, `skip`).
- Fastest schema-based serializer in the benchmarks below.

**Cons**
- No runtime validation of inputs or untrusted buffers.
- `pack()` performs a separate `getSize()` pass before allocating.
- JS/TS-only schema definitions (no cross-language specification).

### [`typed-binary`](https://github.com/iwoplaza/typed-binary)

TypeScript-oriented binary structure serialization with a similar schema workflow. Inspiration for `struct.ts` too! (I built needed a serializer for a project and found `typed-binary`. But it had a few missing features, so I wrote `struct.ts` to fill the gaps.)

**Pros**
- Strong TypeScript type inference and composable schemas (`object`,
  `dynamicArrayOf`, `tupleOf`, `optional`, recursive/generic types).
- Supports reused buffers via `BufferReader` and `BufferWriter`.
- Competitive write speed on short null-terminated strings.

**Cons**
- Narrower primitive and layout feature set (e.g., no `f64`, bitfields, or
  built-in maps).
- Slower `measure()` pass significantly increases full round-trip latency.

### [`borsh`](https://borsh.io/)

Deterministic, cross-language schema-based binary serialization.

**Pros**
- Standardized wire format with implementations across Rust, TypeScript,
  Python, and other languages.
- Simple plain-object schema syntax.

**Cons**
- 6–10x slower than `struct.ts` in benchmarks due to runtime schema traversal
  and per-call allocations.
- No reused-buffer writer API.
- Weaker TypeScript type inference and no low-level layout primitives
  (bitfields, custom endianness, padding).

### [Protocol Buffers](https://protobuf.dev/) (`@bufbuild/protobuf`, `protobufjs`)

Cross-language, tag-based schema serialization standard.

**Pros**
- Mature cross-language ecosystem and tooling (including gRPC).
- Built-in forward and backward schema evolution via numbered field tags.
- Compact varint encoding for small integers.

**Cons**
- Typically requires `.proto` files and a code-generation build step.
- Fixed wire format—cannot describe or parse arbitrary/existing binary layouts.
- Field tags add wire overhead compared to raw packed structs.

### [FlatBuffers](https://flatbuffers.dev/)

Cross-language, zero-copy binary serialization.

**Pros**
- Zero-copy reads directly from the buffer without deserializing the entire
  payload.
- Cross-language support with built-in schema evolution.

**Cons**
- Requires `.fbs` schema files and `flatc` code generation.
- Verbose, non-idiomatic builder API for constructing buffers in JS/TS.
- Larger wire size due to vtables and alignment padding; cannot target custom
  binary formats.

### [`msgpackr`](https://github.com/kriszyp/msgpackr)

High-performance schemaless MessagePack serializer.

**Pros**
- No schema definitions required; works directly on arbitrary JS objects.
- Fastest on complex round-trips thanks to pooled internal buffers (no separate
  measurement pass) and structure caching for repeated object shapes.
- Compact encoding for small integers (variable-width ints).

**Cons**
- Cannot target fixed or custom binary wire layouts.
- Significant size and speed overhead on small flat structs due to embedded
  keys (4x larger and ~4x slower than `struct.ts`).
- No compile-time schema contract.

### [CBOR](https://cbor.io/) (`cbor-x`)

IETF-standardized (RFC 8949) schemaless binary serialization format.

**Pros**
- Open standard with broad cross-language support.
- Self-describing with richer built-in types than JSON or MessagePack
  (dates, binary data, bigints, extensible tags).
- No schema definitions required.

**Cons**
- Cannot define or target custom/fixed binary wire layouts.
- Embedded keys and type tags add size overhead on small flat structs.
- No compile-time schema contract.

### [`zod`](https://zod.dev/)

Runtime validation and parsing for JavaScript/TypeScript values.

**Pros**
- Thorough runtime validation, transformation, and detailed error reporting for
  untrusted data, with strong TypeScript inference.

**Cons**
- Does not define or serialize binary wire layouts. It solves a different
  problem and is best paired with `struct.ts` to validate untrusted inputs
  before calling `pack()`.

## Benchmarks

Measured with [`tinybench`](https://github.com/tinylibs/tinybench) (median
latency in nanoseconds; lower is better).

- **Flat struct:** `{ active: bool, flags: u8, id: i32, score: f32, ratio: f32 }`.
- **Complex payload:** nested struct with `i32`, string, 3-element `f32` tuple,
  optional string, 20-item array of structs (each with `i32`, string, `u8`,
  `bool`), and a 100-element `i32` array.
- `struct.ts` and `typed-binary` use reused buffers for isolated Read/Write
  tests; `borsh` allocates internally. **Full Round-Trip** (`alloc + write + read`)
  is the direct end-to-end comparison across all four libraries.

### Short strings (`cstr` in `struct.ts`, matching `typed-binary` wire size)

| Metric | `struct.ts` | `typed-binary` | `borsh` | `msgpackr` |
| --- | ---: | ---: | ---: | ---: |
| **Flat size** | **14 B** | **14 B** | **14 B** | 57 B |
| **Complex size** | 820 B | 820 B | 886 B | **793 B** |
| **Flat Write** | **180 ns** | 201 ns | 1,663 ns | 741 ns |
| **Flat Read** | **171 ns** | 210 ns | 1,572 ns | 761 ns |
| **Complex Write** | 5,140 ns | **4,970 ns** | 41,387 ns | 5,741 ns |
| **Complex Read** | 8,005 ns | 9,077 ns | 55,924 ns | **6,472 ns** |
| **Complex Round-Trip** | 16,450 ns | 27,872 ns | 97,652 ns | **12,694 ns** |

*(Using length-prefixed `str` instead of `cstr` in `struct.ts` matches `borsh`'s
886 B wire size and improves `struct.ts` Complex Read to **7,053 ns** and
Round-Trip to **15,469 ns** by avoiding null-byte scanning.)*

### Longer strings (`cstr`, +477 B across payload strings)

| Metric | `struct.ts` | `typed-binary` | `borsh` | `msgpackr` |
| --- | ---: | ---: | ---: | ---: |
| **Complex size** | 1,297 B | 1,297 B | 1,363 B | **1,273 B** |
| **Complex Write** | 5,260 ns | **5,180 ns** | 46,226 ns | 6,012 ns |
| **Complex Read** | 7,814 ns | 9,227 ns | 60,924 ns | **7,463 ns** |
| **Complex Round-Trip** | 17,422 ns | 27,382 ns | 108,693 ns | **13,835 ns** |

### Key takeaways

- **Flat structs:** `struct.ts` is the fastest on both reads and writes and
  produces minimal wire sizes (4x smaller and ~4x faster than `msgpackr`).
- **Schema-based round-trips:** `struct.ts` is **1.6–2.0x** faster than
  `typed-binary` (largely due to a ~7x faster size-measurement pass, including
  $O(1)$ sizing for fixed-size arrays) and **6x** faster than `borsh`.
- **String scaling:** `struct.ts` delegates UTF-8 encoding/decoding to
  `TextEncoder`/`TextDecoder`, which closes the write gap with `typed-binary`
  and narrows the read gap with `msgpackr` as strings grow longer.