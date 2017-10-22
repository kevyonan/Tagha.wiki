# Introduction
Tagha itself, though I wish to have an official compiler for it, is not meant to be tied down to a single compiler. Similar to how C itself has many compilers for it. Tagha is only meant to be a minimal runtime that has the bare minimum computation necessary to run C code and to use such C code in an abstracted way.

Tagha itself is an oddity among virtual machines; Tagha's addressing modes are implicitly done by the opcodes themselves compared to other CISC archs like x86, x64. Opcodes may require an immediate value or pop from the stack.

The reasoning behind this is removing the instruction decoding overhead. Real CPUs can obviously read individual bits at almost no cost but a virtual machine will take up computation time to do the same thing. Removing decoding and replacing it with aptly named opcodes doing specific addressing modes increases speed.

To be a worthy abstracted C runtime, speed is a musty must but Tagha should at least be finalized before code-wise optimization.

# C constructs and Tagha Bytecode equivalent
For this section, I'll cover the C constructs and how they should be written by a Tagha-targeting compiler.

### Global Variables
Global Variables are slightly special in that the TBC header must have them included in the global data table.
```c
int l;
void main()
{
}
```

Equivalent TBC bytecode.
```asm
    call    main
    stop
main:
    pushoffset 0 ;load l's address.
    callnat 0,8,1 ;call native that uses the address of the global
    pushl 0
    retn 4    ;return 0
```
