This index covers all public declarations exported from `struct.ts`. Read the
linked topic pages for behavior and examples.

## Base types and low-level operations

| Export | Kind | Documentation |
| --- | --- | --- |
| `Schema<TIn, TOut>` | Abstract class | [Schema core](Schema-Core) |
| `StructBuffer<T>` | Type alias | [Schema core](Schema-Core) |
| `InferSchemaIn<T>` | Type alias | [Schema core](Schema-Core) |
| `InferSchemaOut<T>` | Type alias | [Schema core](Schema-Core) |
| `cursor(bufferLike, offset?)` | Function | [Schema core](Schema-Core) |

## Primitive schemas

| Classes | Singleton values | Documentation |
| --- | --- | --- |
| `Bool` | `bool` | [Primitive schemas](Primitive-Schemas) |
| `U8`, `U16`, `U32`, `U64` | `u8`, `u16`, `u32`, `u64` | [Primitive schemas](Primitive-Schemas) |
| `I8`, `I16`, `I32`, `I64` | `i8`, `i16`, `i32`, `i64` | [Primitive schemas](Primitive-Schemas) |
| `F16`, `F32`, `F64` | `f16`, `f32`, `f64` | [Primitive schemas](Primitive-Schemas) |

## Bytes, strings, and collections

| Export | Kind | Documentation |
| --- | --- | --- |
| `Bytes`, `bytes(size)` | Class and factory | [Bytes and strings](Bytes-and-Strings) |
| `Str`, `str` | Class and singleton | [Bytes and strings](Bytes-and-Strings) |
| `CStr`, `cstr` | Class and singleton | [Bytes and strings](Bytes-and-Strings) |
| `Buffer`, `buf` | Class and singleton | [Bytes and strings](Bytes-and-Strings) |
| `Enum`, `enum_(...values)` | Class and factory | [Collections](Collections) |
| `Array_`, `BoolArray`, `array(schema, len?)` | Classes and factory | [Collections](Collections) |
| `Tuple`, `tuple(...schemas)` | Class and factory | [Collections](Collections) |
| `Map_`, `map(keySchema, valueSchema)` | Class and factory | [Collections](Collections) |

## Layout schemas

| Export | Kind | Documentation |
| --- | --- | --- |
| `Pad`, `pad(size)` | Class and factory | [Structs and layouts](Structs-and-Tuples) |
| `Struct`, `struct(definition)` | Class and factory | [Structs and layouts](Structs-and-Tuples) |
| `PartialStruct`, `struct(definition, true)` | Class and factory overload | [Structs and layouts](Structs-and-Tuples) |
| `Concat`, `concat(...schemas)` | Class and factory | [Structs and layouts](Structs-and-Tuples) |

## Packed fields and alternatives

| Export | Kind | Documentation |
| --- | --- | --- |
| `Bitfield`, `bitfield(definition)` | Class and factory | [Bitfields and unions](Bitfields-and-Unions) |
| `bitset(...names)` | Factory | [Bitfields and unions](Bitfields-and-Unions) |
| `Union`, `union(schemas)` | Class and factory | [Bitfields and unions](Bitfields-and-Unions) |
| `TaggedUnion`, `taggedUnion(definition)` | Class and factory | [Bitfields and unions](Bitfields-and-Unions) |

## Utilities

| Export | Kind | Documentation |
| --- | --- | --- |
| `Optional`, `optional(schema)` | Class and factory | [Optionals, custom schemas, and recursion](Custom-Schemas-and-Utilities) |
| `custom(size, writeFn, readFn)` | Factory | [Optionals, custom schemas, and recursion](Custom-Schemas-and-Utilities) |
| `datetime` | Schema singleton | [Optionals, custom schemas, and recursion](Custom-Schemas-and-Utilities) |
| `uuid` | Schema singleton | [Optionals, custom schemas, and recursion](Custom-Schemas-and-Utilities) |
| `LazySchema`, `lazy(schemaFn)` | Class and factory | [Optionals, custom schemas, and recursion](Custom-Schemas-and-Utilities) |