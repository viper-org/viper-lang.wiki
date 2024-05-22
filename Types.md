### <span title="IntegralTypes">Integral Types</span>
Viper currently contains 8 integral types:
  * `i8`
  * `i16`
  * `i32`
  * `i64`
  * `u8`
  * `u16`
  * `u32`
  * `u64`

Integral types beginning with an `i` are signed, and those beginning with a `u` are unsigned.

These types may be explicitly converted from one to another, for example:
```
let x: i8 small = 4;
let y: i32 large = (i32)small;
```
For more info, see the casting section below.

### <span title="PointerTypes">Pointer Types</span>
You may declare a pointer type by writing a `*` after the name of the type you are pointing to.
You are allowed to declare a pointer type to a pointer type, with no limit on how many levels of pointers you have.
For example:
* `i32*`
* `i8**`

### <span title="ArrayTypes">Array Types</span>
Array types store a series of items of a specified type. The size of the array must be a constant value. To declare an array type, square brackets(`[]`) are used following the base type name. The size of the array is put inside of the square brackets. The base type of an array type may be any type that may have a value assigned to it(i.e. not a void type).
For example:
* `i8[13]`
* `i64*[8]`

### <span title="VoidTypes">Void Types</span>
Viper also contains a `void` type, which may not be used in any context, except for a function.<br>
Values are not allowed to have a `void` type, which means a function with a void return type may not return a value.

### <span title="StructTypes">Struct Types</span>
For information about structs, see [Structs](https://github.com/viper-org/viper-lang/wiki/structs)


### <span title="TypeCasting">Casting Rules</span>
If a value is not of the required type, it may be casted so that it can be used as a different type. Not all types may be casted to others.
Integral type casting:
* Other integral types - If an integral value is required to be casted to another integral type, it will be either extended or truncated to fit the destination type
* Pointer types - Integral values may be casted to pointer types where their values will be interpreted as a memory address
* Array types - Integral values may not be casted to array types
* Void types - Integral values may not be casted to void types<br><br>

Pointer types:
* Integral types: If a pointer value is required to be casted to an integral type, the memory address of the pointer is interpreted as an integer and truncated if required(Data loss may occur if casting to an integral type that does not fit a full memory address)
* Other pointer types: Pointer to pointer casts will result in the memory address being re-interpreted as the destination pointer type
* Array types: Pointer values may not be casted to array types
* Void types: Pointer values may not be casted to void types<br><br>

Array types:
* Integral types - Array values may not be casted to integral types
* Pointer types - If an array value is casted to a pointer, the array is "decayed"(the address of the 0th element of the array is taken)
* Other array types - Array values may not be casted to other array types
* Void types - Array types may not be casted to void types<br><br>

Void types:<br>
Values with a void type do not exist therefore they cannot be casted

Struct types:<br>
Struct types may not be casted to other types, instead copy them byte-by-byte or use a function to copy the values