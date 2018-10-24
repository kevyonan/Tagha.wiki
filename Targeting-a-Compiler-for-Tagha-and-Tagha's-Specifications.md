# Introduction
Tagha itself, though I wish to have an official compiler for it, is not meant to be tied down to a single compiler. Similar to how C and C++ itself has many compilers for it. Tagha is only meant to be a minimal runtime that has the bare bones environment necessary to run C code and to use such C code in an abstracted way.

To be a worthy abstracted C runtime environment, giving Tagha runtime speed is a hard requirement and has the following specifications needed to accommodate it.

# Tagha specification

* `double` and `long double` should always be 8 bytes in data size.
* `float` as defined by the IEEE.
* Tagha's push and pop operations manipulates the stack by 8 bytes.
* Local function data should be aligned by a 16 byte boundary.
* `long`, `size_t`, and `long long` should be 8 bytes in data size.
* all binary math operations assume both operands are the same size.
* Bytecode Function calling convention is through the registers first and then stack, calling convention uses registers `rsemkath` to `rtaw` for the first 8 arguments. `semkath` will contain the 1st argument up to `rtaw` which will contain the 8th argument, remaining params will be dumped to the stack.
* for C++, the `this` pointer will be contained in `rsemkath`.
* Function return values always return in the `ralaf` register (`ralaf` is the accumulator though it's general purpose). This includes return values for natives. If the return data is larger than 64-bits, then optimize the function to take a hidden pointer obviously.
* For consistency with natives, all native functions returning a struct scalar must be optimized to pass a hidden pointer instead if the struct scalar is not small enough to fit in a register.
* In order to accommodate for natives, Tagha requires, if possible, that explicitly `extern`'d functions must emit native-oriented syscall opcodes.
Example:
```c
extern int puts(const char *);
```

* Calling convention for exported C natives requires that if a native takes 8 or less parameters, then registers `semkath` to `taw` will contain the first 8 arguments.
* If the exported native requires more than 8 parameters, then ALL parameters shall be dumped to the stack with the arguments pushed from right to left (cdecl).
* `argc` and `argv` are implemented in scripts but `env` variable is not implemented (I see no reason to implement as of currently).

# Tagha Script File Format
![TBC Script Format](https://pre00.deviantart.net/613c/th/pre/f/2018/280/d/9/tagha_script_file_structure_by_assyrianic-dbrxf28.png)