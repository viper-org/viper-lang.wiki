### <span title="IntegralTypes">Integral Types</span>
Viper currently contains 4 integral types:
  * `int8`
  * `int16`
  * `int32`
  * `int64`
These types may be implicitly converted from one to another, for example:
```
let int8 small = 4;
let int32 large = small;
```

### <span title="PointerTypes">Pointer Types</span>
You may declare a pointer type by writing a `*` after the name of the type you are pointing to.
You are allowed to declare a pointer type to a pointer type, with no limit on how many levels of pointers you have.
For example:
* `int32*`
* `int8**`

### <span title="ArrayTypes">Array Types</span>
Array types store a series of items of a specified type. The size of the array must be constant and known at compile-time. To declare an array type, square brackets(`[]`) are used following the base type name. The size of the array is put inside of the square brackets. The base type of an array type may be any type that may have a value assigned to it(i.e. not a void type).
For example:
* `int8[13]`
* `int64*[8]`

### <span title="VoidTypes">Void Types</span>
Viper also contains a `void` type, which may not be used in a variable declaration, except for a function.<br>
Values are not allowed to have a `void` type, which means a function with a void return type may not return a value.

### <span title="ClassTypes">Class Types</span>
For information about classes, see [Classes](https://github.com/viper-org/viper-lang/wiki/classes)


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