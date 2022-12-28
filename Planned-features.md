### <span title="StdLib">Standard Library</span>
* String class<br>
Automatically manages lifetime of heap allocated string<br>
Methods to substring, cast and concatenate strings
* Conversion methods<br>
Primitives to other primitive types<br>
Primitives to string and vice versa
* Full I/O support<br>
Output to stdout, stderr and files on the system<br>
Input from stdin and files<br>
Filesystem support
* Math functions

### <span title="CoreFeatures">Core features</span>
* Floating point types<br>
`float32` and `float64`
* Variant types and match syntax<br>
Variant types that can store one of a set of types: `(int8 | string)`<br>
Match syntax to switch based on the stored type:<br>
```
match myVariantValue {
    int8 intValue {
        doSomething(intValue);
    }
    string strValue {
        doSomethingElse(strValue);
    }
}
```
* Modules<br>
Organize code into sections<br>
`System` module for standard library<br>
Nested standard modules such as `System.IO` or `System.Math`
* Generics<br>
Generic classes:
```
class List<type T> {

}
```
Generic functions:
```
let void doSomething<type T>(T a) = {

}
```
Generic modules:
```
module foo<type T> {

}
```

### <span title="CompilerFeatures">Compiler features</span>
* Proper semantic analysis
* Better typechecking
* Moving away from LLVM to custom IR and codegen
* Project manager
* Package manager and package database