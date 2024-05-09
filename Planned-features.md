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
`f32` and `f64`
* Variant types and match syntax<br>
Variant types that can store one of a set of types: `(i8 | string)`<br>
Match syntax to switch based on the stored type:<br>
```
match myVariantValue {
    i8 intValue {
        doSomething(intValue);
    }
    string strValue {
        doSomethingElse(strValue);
    }
}
```
* Generics<br>
Generic structs:
```
struct List<type T> {
    ...
}
```
Generic functions:
```
func @doSomething<type T>(T a) -> void = {
    ...
}
```

### <span title="CompilerFeatures">Compiler features</span>
* Proper semantic analysis
* Better typechecking
* Project manager
* Package manager and package database