# Introduction
Tagha itself, though I wish to have an official compiler for it, is not meant to be tied down to a single compiler. Similar to how C itself has many compilers for it. Tagha is only meant to be a minimal runtime that has the bare minimum computation necessary to run C code and to use such C code in an abstracted way.

Tagha itself is an oddity among virtual machines; Tagha's addressing modes are implicitly done by the opcodes themselves compared to other CISC archs like x86, x64. Opcodes may require an immediate value or pop from the stack.

The reasoning behind this is removing the instruction decoding overhead. Real CPUs can obviously read individual bits at almost no cost but a virtual machine will take up computation time to do the same thing. Removing decoding and replacing it with aptly named opcodes doing specific addressing modes increases speed.

To be a worthy abstracted C runtime, speed is a musty must but Tagha should at least be finalized before code-wise optimization.

# Tagha C specification

* A compiler targeting Tagha must be able to support all or most of the C11 standard concerning runtime. (Tagha cannot do multithreading as C11 demands given its implementation and purpose)
* Tagha currently does NOT support the `long double` type as there are no math opcodes that support it, perhaps in the future but likely not; any long double type must compile as "double" OR use natives. Same can be assumed for the `_Complex` type.
* Tagha does support 32-bit and 64-bit floating point operations.
* Tagha's push and pop operations manipulates the stack by 8 bytes regardless of data type.
* Local function data should be aligned within 8 byte boundaries. If a struct is 20 bytes, , it'll need a 4-byte padding.
* Tagha can address the `char`, `short`, `int32`, and `long` data types.
* `long` and `long long` should always be 8 bytes in size.
* all binary math operations assume both operands are the same size.
* Function return values always return as 8 bytes (might be increased in the future with special opcode).
* In order to accommodate for natives, Tagha might require a `native` or `host` keyword in order to make it easier for the compiler to generate the native information in the header and/or emit native-oriented opcodes.
Example would be such as:
```c
// example.h
native int puts(const char *);
```

If the compiler is smart enough, you may not need this but my original idea was that the compiler would differentiate between natives and regular functions based on whether the function has an implementation and is used, if there's no function implementation then the compiler would assume the function is a native.
Here's a code example explaining this:
```c
// example.h again
void func1();    // forward declared
void func2();    // forward declared

// example.c
void func2()    // func2 is implemented
{
}

int main()
{
    func1();    // func1 is declared and used but not implemented, compiles into native appropriate bytecode
    func2();    // func2 is declared and implemented, compiles into function call appropriate bytecode
}
```
