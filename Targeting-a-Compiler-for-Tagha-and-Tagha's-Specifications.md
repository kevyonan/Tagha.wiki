# Introduction
The Tagha Runtime Environment, though I wish to have an official compiler for it, is not meant to be tied down to a single compiler. Similar to how C and C++ have many compilers for them. Tagha is only meant to be a minimal runtime that has the bare bones environment necessary to run bytecode compiled from C code.

To be a worthy C runtime environment, giving Tagha runtime speed is a hard requirement and has the following specifications needed to accommodate it.

# Tagha Required C Specifications

* `double` and `long double` should always be 8 bytes in data size.

* `float` and `double` are as defined by the IEEE.

* `long`, `size_t`, and `long long` should be 8 bytes in size.

* all binary math operations assume both operands are the same size.

* Return values always go in the `r0` register. This includes return values for natives. If the return data is larger than 64-bits, then optimize the function/native to use a hidden pointer parameter or use multiple registers as the return value.

* `argc` and `argv` are implementation-defined for Tagha, so `main` could have any type of parameters as necessary to script devs.

* if `argv` contains pointers that are not owned by the script's memory allocator, then **the VM _will_ throw a runtime exception if the bytecode dereferences them**. Keep this in mind when passing objects to the scripts. A workaround for this is to allocate from the script's own runtime heap, copy data to it, and pass that to `main`.