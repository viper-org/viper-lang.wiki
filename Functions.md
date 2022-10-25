### <span title="DefineFunc">Defining functions</span>
To declare a function, you must specify the [type](https://github.com/viper-org/viper-lang/wiki/Types), name and initialization value of the function.

The initialization value may be:
* A compound statement: ```let int32 main() = { return 0; }```
* A single line return statement: ```let int32 main() = return 0;```
* Or a single line value that will be returned: ```let int32 main() = 0;```

A function will automatically create it's own scope, which means that any argument or variable inside the function may only be accessed inside of that function.

Functions must return a value unless they have type [`void`](https://github.com/viper-org/viper-lang/wiki/Types#void-types), in which case they will assume to return a void value at the end of the function.
Functions may be declared with parameters, which go inside of the parentheses in the declaration like so:
```
let int32 Square(int32 num) = {
    return num * num;
}
```
Currently, functions may have up to 4 parameters.
### <span title="CallFunc">Calling Functions</span>
To call a function, simply type the name of the function followed by a set of parentheses containing any arguments you would like to pass to the function:
* `MyFunc()`
* `Square(24)`

The arguments you pass to the function will follow the C Calling Convention of the platform(currently the [Win64](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention?view=msvc-170#parameter-passing) and System V AMD64 ABI are supported).

The arguments you pass to the function must match the types of the parameters in the function declaration.
A function call may be an expression or a statement.

### <span title="ImportFunc">Importing Functions</span>
Functions can be imported from another file in the project, a library or other external source.
You must specify the name, type and any arguments of the function you are importing:
```
import void WriteString(int8* str);
```

The function can then be called like one defined in the file.

```
WriteString("Hello");
```