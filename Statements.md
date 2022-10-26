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


### <span title="WhileStmts">While statements</span>
While statements are used to execute code repeatedly based on a condition. They can be used to loop over an array or similar.
The condition must be in parentheses:
```
while(myVar != 0) {
    WriteString("Hello World!\n")
}
```

### <span title="IfStmts">If statements</span>
If statements are used to execute code if a condition is met. Like while loops, the condition must be in parentheses:
```
if(myVar == true)
    WriteString("True");
```
 They may also contain an `else` branch which will be executed if the condition is not met:
```
if(userAge > 8)
    WriteString("You are old enough!")
else
    WriteString("You are not old enough.")
```
If-elses may also be chained.