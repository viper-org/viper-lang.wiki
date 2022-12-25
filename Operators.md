Operators may be either unary or binary.<br>
Unary operators only require a single operand and can either be prefix(the operand comes before the operator) or postfix(the operand comes after the operator).<br>
Binary operators require two operands on either side of the operator. The types of the operands of binary operators must match.

### <span title="MathOps">Mathematical operators</span>
Viper contains 5 mathematical operators
Binary:
* `+` - Addition, adds the left and right together: `4 + 6`. Precedence - 35
* `-` - Subtraction, subtracts the right from the left: `3 - 1`. Precedence - 35
* `*` - Multiplication, multiplies the left and right: `7 * 2`. Precedence - 40
* `/` - Division, divides the left by the right: `4 / 2`. Precedence: 40<br>
Unary:
* `-` - Negates the operand, prefix operator: `-6`. Precedence - 50


### <span title="CmpOps">Comparison operators</span>
There are currently 4 comparison operators, which are also all binary operators:
* `==` - Equality, checks if the left and right are equal to each other: `1 == 1`. Precedence - 25
* `!=` - Inequality, checks if the left and right are not equal: `2 != 6`. Precedence - 25
* `<` - Less than, checks if the left is less than the right: `6 < 8`. Precedence - 30
* `>` - Greater than, checks if the left is greater than the right: `4 > 1`. Precedence - 30<br>
All of these operations will return a [bool](https://github.com/viper-org/viper-lang/wiki/types) type.


### <span title="MemOps">Memory operators</span>
There are 2 memory operators, both of which are unary operators, meaning they only require a single operand. They are:
* `#` - Address-of, returns the memory address of the variable operand in the form of a pointer: `#myVariable`. Precedence - 50
* `@` - Indirection/Dereference, returns the data pointed to by the operand: `@myPointer`. Precedence - 50<br>
These are both prefix unary operators.


### <span title="AssignmentOps">Assignment Operators</span>
Assignment operators change the value of a variable, member or pointer dereference. Compound assignment operators are assignment operators which modify the existing value.
* `=` - Assignment, assigns the right operand to the left: `myVar = 12`. Precedence - 10
* `+=` - Adds the right operand to the left then assigns it to the left. Equivalent to `left = left + right`. Precedence - 10
* `-=` - Subtracts the right operand from the left then assigns it to the left. Equivalent to `left = left - right`. Precedence - 10
* `*=` - Multiplies the left operand by the right then assigns it to the left. Equivalent to `left = left * right`. Precedence - 10
* `/=` - Divides the left operand by the right then assigns it to the left. Equivalent to `left = left / right`. Precedence - 10


### <span title="SpecialOps">Special operators</span>
Special operators do not fit in to any other category.
* `.` - Accesses the member on the right of the left hand object. Member may be a class field, method or extension method, or other property of any value:
    * `foo.bar`
    * `foo.method()`
    * `12.toString()`<br>
If used on a pointer to object, it will be implicitly dereferenced. Precedence - 50
* `new` - Used for calling a constructor of a class: `new String("hello");`. Precedence - 50
* `as` - Casts the left operand to the type specified as the right operand: `1 as int8`. Left type must be able to be casted to the wanted type. See [Casting Rules](https://github.com/viper-org/viper-lang/wiki/Types#casting-rules) for more info. Precedence - 45