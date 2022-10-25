# Installation
A brief guide on how to install the viper compiler<br><br>
## Dependencies required
* Any g++ version with c++17
* Make

## Installing
1. Clone the GitHub repository<br>
```
git clone https://github.com/viper-org/viper-lang
```
2. Build the Viper compiler by running<br>
```
make all
```
<br>


---

### Note
If the build is taking a long time, you can use make's `-j` flag to speed up the build. It is reccomended to use `-j{Number of threads on your system + 2}` for the fastest build.


# Guide
A simple viper "Hello World" program looks like this:

```
import void WriteString(int8* str, int32 size);
let int32 main() = {
  WriteString("Hello World!\n", 13);
  return 0;
}
```
The first line imports the [WriteString](https://github.com/viper-org/viper-lang/wiki/Standard-Library#IO) function so it can be used later to print the string `Hello World!` followed by a newline.