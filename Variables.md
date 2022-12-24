### <span title="DeclareVar">Declaring variables</span>
Variables may either be global(can be accessed anywhere in the file) or local(can only be accessed inside the declared scope or inner scopes).
To declare a variable, you must specify the name and [type](https://github.com/viper-org/viper-lang/wiki/Types):
* Local variable: ```let int32 myVariable = 23;```
* Global variable: ```let global int32 myVariable = 23;```

The type of a variable may not be [`void`](https://github.com/viper-org/viper-lang/wiki/Types/void-types) as values are not allowed to have this type.

Unlike a function, the initialization value is not required so you may leave a variable uninitialized until later.
The initialization value of a global variable must be a constant value.


Note: Make sure not to include the ```()``` after the variable name as this will make the compiler assume you are attempting to define a function.


### <span title="ReferenceVar">Referencing variables</span>
To use a variable, simply type the name of the variable:
```myVariable```

This will return the value of the variable or, will allow you to change the value of the variable if used as the left hand side of an [assignment operation](https://github.com/viper-org/viper-lang/wiki/Operators#special-operators).