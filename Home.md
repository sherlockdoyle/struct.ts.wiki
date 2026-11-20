# Introduction

`struct.ts` is a TypeScript library for describing binary layouts and packing
and unpacking typed values. Define a schema from reusable primitive and
composite types, then use it to create or read an `ArrayBuffer`. And it's fast too! :)

## Features

- Infer input and output types from schema definitions.
- Compose primitives into records, collections, tuples, bitfields, and unions.
- Specify binary details such as field order, endianness, fixed lengths, and
  padding.
- Use the same schemas for whole-buffer `pack`/`unpack` or cursor-based
  operations inside a larger buffer.
- Extend the built-in schemas with custom and lazy schemas.

`struct.ts` does not validate values at runtime. Use it with trusted values and
well-formed data, or validate untrusted application input separately before
packing it.

This wiki documents the public API exported by `struct.ts`.

## Learn in order

- [Features and comparisons](Features-and-Comparisons): what the library does
  and how it differs from binary serialization and validation tools.
- [Getting started](Getting-Started): install the package, define a schema, and
  pack and unpack values.
- [Basic usage and common operations](Basic-Usage-and-Examples): everyday
  composition, sizing, cursors, and in-place updates.
- [Primitive schemas](Primitive-Schemas): booleans, integers, and floats.
- [Bytes and strings](Bytes-and-Strings): fixed byte sequences, strings, and
  buffers.
- [Structs and layouts](Structs-and-Tuples): records, padding, partial updates,
  and concatenated layouts.
- [Bitfields and unions](Bitfields-and-Unions): packed fields and alternative
  layouts.
- [Collections](Collections): enums, arrays, tuples, and maps.
- [Optionals, custom schemas, and recursion](Custom-Schemas-and-Utilities):
  nullable values, custom codecs, dates, UUIDs, and lazy recursive schemas.
- [Schema core and cursors](Schema-Core): schema types, buffer typing, sizing,
  and lower-level cursor operations.
- [API index](API-Index): every exported class, factory, value, and type alias.