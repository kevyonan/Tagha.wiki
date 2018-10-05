# Introduction
Tagha itself, though I wish to have an official compiler for it, is not meant to be tied down to a single compiler. Similar to how C itself has many compilers for it. Tagha is only meant to be a minimal runtime that has the bare bones environment necessary to run C code and to use such C code in an abstracted way.

To be a worthy abstracted C runtime environment, giving Tagha runtime speed is a hard requirement and has the following specifications needed to accommodate it.

# Tagha C specification

* A compiler targeting Tagha must be able to support all or most of the C11 standard concerning runtime. (Tagha cannot do multithreading as C11 demands given its implementation and purpose unless the multithreading is through natives).
* `double` and `long double` should always be 8 bytes.
* `float` is defined as 32-bit single precision as defined by the IEEE.
* Tagha's push and pop operations manipulates the stack by 8 bytes.
* Local function data should be aligned by a 16 byte boundary.
* `long`, `size_t`, and `long long` should be 8 bytes in size.
* all binary math operations assume both operands are the same size.
* Function calling convention is through the registers first and then stack, calling convention uses registers `semkath` to `taw` for the first 8 arguments, the remaining arguments are then pushed to the stack. `semkath` will contain the 1st argument up to `taw` which will contain the 8th argument.
* Function return values always return in the `alaf` register (`alaf` is the accumulator though it's general purpose). This includes return values for natives. If the return data is larger than 64-bits, then optimize the function to take a hidden pointer.
* For consistency with natives, all native functions returning a struct scalar must be optimized to pass a hidden pointer instead, unless the struct is small enough to fit in a register. If the struct is 8 bytes or less, you may have a register store the entire struct scalar.
* In order to accommodate for natives, Tagha might require a `native` or `host` keyword in order to make it easier for the compiler to generate the native information in the header and/or emit native-oriented syscall opcodes.
Example would be such as:
```c
// example.h
native int puts(const char *);
```

If the compiler is smart enough, you may not need this; my original idea was the compiler would differentiate between native and regular functions based on whether the function has a compiled implementation and is used, if there's no function implementation then the compiler could assume the function is a native.
Here's a code example explaining this:
```c
// example.h again
void func1();    // func1 declared, extern scope
void func2();    // func2 declared, extern scope

// example.c
void func1()    // func1 is implemented
{
}

int main()
{
    func1();    // func1 is declared, implemented, and invoked, compiles into function call bytecode.
    func2();    // func2 is declared, extern scope, and invoked but not implemented, compiles into syscall bytecode
}
```
* Calling convention for exported C natives is the same as normal bytecode functions, registers `semkath` to `taw` will contain the first 8 arguments, remaining arguments are dumped to the stack.
* `argc` and `argv` are implemented in scripts but `env` variable is not implemented (I see no reason to implement as of currently).

# Tagha Script File Format
![TBC Script Format](https://pre00.deviantart.net/c0a0/th/pre/f/2018/278/9/b/tagha_script_file_structure_by_assyrianic-dbrxf28.png)