All statements require a semicolon(`;`) at the end of them to signify the end.

### <span title="RetStmts">Return statements</span>
The return statement allows you to return a value from a function/method. The type of the value must either match the return type of the function, or be castable to it.<br>
It is necessary to explicitly return from a function unless the function has return type `void`<br>
Note: If the return type is [`void`](https://github.com/viper-org/viper-lang/wiki/Types#void-types), you may not return a value.
```
return 0;
```

### <span title="LetStmts">Let statements</span>
The `let` keyword may be used to declare/define a new function or variable. See [Declaring Variables](https://github.com/viper-org/viper-lang/wiki/Variables#declaring-variables) for more info.


### <span title="WhileStmts">While statements</span>
While statements are used to execute code repeatedly while a condition is true. They can be used to loop over an array or similar.
The condition must be in parentheses:
```
while(myVar != 0) {
    print("Hello World!\n")
}
```

### <span title="IfStmts">If statements</span>
If statements are used to execute code if a condition is met. Like while loops, the condition must be in parentheses:
```
if(myVar == true)
    print("True");
```
 They may also contain an `else` branch which will be executed if the condition is not met:
```
if(userAge > 8)
    print("You are old enough!")
else
    print("You are not old enough.")
```
If-elses may also be chained.

### <span title="ForStmts">For statements</span>
For statements are used to iterate over a set of values. They contain an init statement, a condition which the loop will check before iteration, and an iteration expression which is executed after each iteration. All three of these statements must be in parentheses:
```
for (let i: i32 = 0; i < 10; i += 1)
    print(messages[i]);
```

### <span title="BreakStmts">Break Statement</span>
The `break` statement is used to exit the currently active loop or switch statement. It exits the loop/switch statement to the default exit point, i.e. the location in the program which is executed immediately after the loop/switch exits.

### <span title="ContinueStmts">Continue statement</span>
The `continue` statement is used to skip the remaining execution of the current iteration of a loop. It effectively ends the iteration early and jumps to the condition of the loop.

### <span title="SwitchStmts">Switch Statements</span>
Switch statements are used to select a specific block of code to execute based on several possible conditions. It is used as an alternative to chains of if-else blocks. Currently only integral and enum types may be used as the condition of a switch statement, however in future struct types will be able to provide custom comparators to a switch statement. The condition must be in parentheses, and each case must be declared using the `case` or `default` keywords:
```
switch (something) {
    case 1:
        print("Number is one");
        break;
    case 2:
        print("Number is two");
        break;
    default:
        print("Number is neither one nor two");
        break;
}
```

Notes:
* Each case must end with a `break` statement, otherwise execution will fall through to the next case
* Cases may not be duplicate, there can only be one `case` for each condition, including `default`
* Variables may not be declared inside the case body unless they are declared within a compound statement inside of the case body