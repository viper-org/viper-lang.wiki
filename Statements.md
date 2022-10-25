All statements require a semicolon(`;`) at the end of them to signify the end.

### <span title="RetStmts">Return statements</span>
The return statement allows you to return a value from a function/method. The type of the value must either match the return type of the function, or be castable to it.<br>
It is necessary to explicitly return from a function unless the function has return type `void`<br>
Note: If the return type is [`void`](https://github.com/viper-org/viper-lang/wiki/Types#void-types), you may not return a value.
```
return 0;
```

### <span title="LetStmts">Let statements</span>
The `let` keyword may be used to declare/define a new function or variable. See [Defining Functions](https://github.com/viper-org/viper-lang/wiki/Functions#defining-functions) and [Declaring Variables](https://github.com/viper-org/viper-lang/wiki/Variables#declaring-variables) for more info.


### <span title="ImportStmts">Import statements</span>
Import statements are used to bring in a function from another file, library or similar. For more info, see [Importing Functions](https://github.com/viper-org/viper-lang/wiki/Functions#importing-functions)