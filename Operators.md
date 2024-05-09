Operators may be either unary or binary.<br>
Unary operators only require a single operand and can either be prefix(the operand comes before the operator) or postfix(the operand comes after the operator).<br>
Binary operators require two operands on either side of the operator. The types of the operands of binary operators must match(except for adding a value to a pointer, in which case the types must be pointer and integral).<br>

### <span title="MathOps">Mathematical/logical operators</span>
Viper contains 8 mathematical/logical operators
Binary:
* `+` - Addition, adds the left and right together: `4 + 6`. Precedence - 70
* `-` - Subtraction, subtracts the right from the left: `3 - 1`. Precedence - 70
* `*` - Multiplication, multiplies the left and right: `7 * 2`. Precedence - 75
* `&` - Performs a bitwise AND between the left and right, `5 & 8`. Precedence - 45
* `|` - Performs a bitwise OR between the left and right: `9 | 3`. Precedence - 35
* `^` - Performs a bitwise XOR between the left and right: `1 ^ 5`. Precedence - 40
Unary:
* `-` - Negates the operand, prefix operator: `-6`. Precedence - 85
* `~` - Performs a bitwise not on the operand, prefix operator: `~6`. Precedence - 85


### <span title="CmpOps">Comparison operators</span>
There are currently 6 comparison operators, which are also all binary operators:
* `==` - Equality, checks if the left and right are equal to each other: `1 == 1`. Precedence - 50
* `!=` - Inequality, checks if the left and right are not equal: `2 != 6`. Precedence - 50
* `<` - Less than, checks if the left is less than the right: `6 < 8`. Precedence - 55
* `>` - Greater than, checks if the left is greater than the right: `4 > 1`. Precedence - 55
* `<=` - Less than or equal, checks if the left is less than the right, or they are equal to each other: `5 <= 5`. Precedence - 55
* `>=` - Greater than or equal, checks if the left is greater than the right or they are equal to each other: `4 >= 1`. Precedence - 55<br>
All of these operations will return a [bool](https://github.com/viper-org/viper-lang/wiki/types) type.


### <span title="MeberOps">Member access operators</span>
There are 4 member access operators:
* `&` - Address-of, returns the memory address of the variable operand in the form of a pointer: `&myVariable`. Precedence - 85
* `*` - Indirection/Dereference, returns the data pointed to by the operand: `*myPointer`. Precedence - 85
These are both prefix unary operators.

Assignment operators change the value of a variable, member or pointer dereference. Compound assignment operators are assignment operators which modify the existing value.
* `=` - Assignment, assigns the right operand to the left: `myVar = 12`. Precedence - 10
* `+=` - Adds the right operand to the left then assigns it to the left. Equivalent to `left = left + right`. Precedence - 10
* `-=` - Subtracts the right operand from the left then assigns it to the left. Equivalent to `left = left - right`. Precedence - 10
* `*=` - Multiplies the left operand by the right then assigns it to the left. Equivalent to `left = left * right`. Precedence - 10

Member access operator:
* `.` - Accesses the member on the right of the left hand object. Member may be a struct field or method:
    * `foo.bar`
    * `foo.method()`

### <span title="SpecialOps">Special operators</span>
Special operators do not fit in to any other category.

* Cast operator - casts a value of one type to another type. The value must be "castable" to the destination type. For more information, see [Casting Rules](https://github.com/viper-org/viper-lang/wiki/Types#casting-rules)