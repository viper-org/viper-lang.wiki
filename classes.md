### <span title="DefiningClasses">Defining Classes</span>
To define a class, the only required thing to be specified is a name. However, you may add any fields, member functions or constructors that your class requires.
Example:
```
class foo {
    foo() = {
        this.bar = 0;
    }
    int32 bar;
}
```

### <span title="ClassFields">Fields</span>
Class fields are similar to variables, in that they require a type and a name. Currently, they may not have a default value. They can be assigned to or used like any other variables. They do not require the `let` keyword:
* `int32 size`
* `int8* message`

### <span title="MemberFuncs">Member Functions</span>
Classes may have 0 or more member functions. They act similarly to regular functions although they can act directly on their objects and have an implicit parameter which is a pointer to the class type. This parameter(named `this`) can be used to access fields in the object, or to call other member functions. Defining member functions is identical to defining regular functions, except not requiring the `let` keyword:
```
int32 getSize() = {
    return this.size;
}
```

### <span title="Constructors">Constructors</span>
Constructors are special functions that allow you to create an instance of your class. They can take parameters like any other function, although these are generally used to assign initial values to fields. They also have an implicit `this` variable although unlike member functions it is not a pointer. If a constructor has 0 parameters, it is named a "default constructor".
Constructors do not require a type to be specified, as the return type is the class itself:
```
myClass(int32 size) = {
    this.size = size;
}
```

To call a constructor, the `new` keyword is required:
`new myClass(24)`