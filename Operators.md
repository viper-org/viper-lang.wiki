Operators may be either unary or binary.<br>
Unary operators only require a single operand and can either be prefix(the operand comes before the operator) or postfix(the operand comes after the operator).<br>
Binary operators require two operands on either side of the operator.

### <span title="MathOps">Mathematical operators</span>
Viper contains 3 mathematical operators, which are:
* `+` - Addition, adds the left and right together
* `-` - Subtraction, subtracts the right from the left
* `*` - Multiplication, multiplies the left and right
These are all binary operators.

Note: There is also a divison operator however this is currently unimplemented.


### <span title="CmpOps">Comparison operators</span>
There are currently 4 comparison operators, which are also all binary operators:
* `==` - Equality, checks if the left and right are equal to each other
* `!=` - Inequality, checks if the left and right are not equal
* `<` - Less than, checks if the left is less than the right
* `>` - Greater than, checks if the left is greater than the right

All of these operations will return a [bool]() type.


### <span title="MemOps">Memory operators</span>
There are 2 memory operators, both of which are unary operators, meaning they only require a single operand. They are:
* `#` - Address-of, returns the memory address of the variable operand in the form of a pointer
* `@` - Indirection/Dereference, returns the data pointed to by the operand
These are both prefix unary operators.


### <span title="SpecialOps">Special operators</span>
Viper currently only contains one special operator:
* `=` - Assignment, assigns the right operand to the left.

This is a binary operator, and currently the left operand must be a variable.

The right operand's type does not have to match the left's, the compiler will attempt to convert the types to match.