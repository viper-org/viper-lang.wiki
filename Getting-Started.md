# Installation
A brief guide on how to install the viper compiler<br><br>
## Dependencies required
* Any g++ version with c++17
* LLVM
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
let int32 Main() = {
  _Print("Hello World!\n");
}
```