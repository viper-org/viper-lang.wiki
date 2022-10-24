### <span title="DeclareVar">Declaring variables</span>
To declare a variable, you must specify the name and type: ```let int32 myVariable = 23;```

Unlike a function, the initialization value is not required so you may leave a variable uninitialized until later.

Note: Make sure not to include the ```()``` after the variable name as this will make the compiler assume you are attempting to define a function.


### <span title="ReferenceVar">Referencing variables</span>
To use a variable, simply type the name of the variable:
```myVariable```

This will return the value of the variable or, will allow you to change the value of the variable if used as the left hand side of an `=` operation.