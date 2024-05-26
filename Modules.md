# Modules

## Creating modules
Modules are implicitly created whenever you create a viper file(`.vpr`). The path to the module depends on the import paths of the file that is importing it

## Importing modules
To import a module, a valid path to the module's file must be used in conjunction with the `import` keyword. The path must be relative to one of the provided import paths, or the default import path, which is the directory of the file

Importing a module with path relative to the current file `hello/hi.vpr` would be done as follows:
```
import hello.hi
```

Once a module has been imported, all of the symbols that were exported (using the `export` keyword) will be made available as if they were used directly in that file.

## Exporting symbols
All symbols that are to be exported from a module to any files that import that module must be declared using the `export` keyword before their name:
```
export func @test() -> i32 = 1;
```
This allows the symbols to be used as normal in any importing file. Symbols exported inside a namespace are exported within their namespace, and must be used as such in the importing file