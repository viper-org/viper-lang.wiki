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

### <span title="VoidTypes">Void Types</span>
Viper also contains a `void` type, which may not be used in a variable declaration, except for a function.<br>
Values are not allowed to have a `void` type, which means a function with a void return type may not return a value.