# Introduction
Tagha itself, though I wish to have an official compiler for it, is not meant to be tied down to a single compiler. Similar to how C itself has many compilers for it. Tagha is only meant to be a minimal runtime that has the bare minimum computation necessary to run C code and to use such C code in an abstracted way.

Tagha itself is an oddity among virtual machines; Tagha's addressing modes are implicitly done by the opcodes themselves compared to other CISC archs like x86, x64. Opcodes may require an immediate value or pop from the stack.

The reasoning behind this is removing the instruction decoding overhead. Real CPUs can obviously read individual bits at almost no cost but a virtual machine will take up computation time to do the same thing. Removing decoding and replacing it with aptly named opcodes doing specific addressing modes increases speed.

To be a worthy abstracted C runtime, speed is a musty must but Tagha should at least be finalized before code-wise optimization.

# C constructs and Tagha Bytecode equivalent
For this section, I'll cover the C constructs and how they should be written by a Tagha-targeting compiler.

### Global Variables
Global Variables are slightly special in that the TBC header must have them included in the global data table.
The compiler is responsible to pick and choose the offset of a global but the first global must have an offset of 0.
Recall from Tagha Script structure article that the Global data table requires the name of the global, offset, bytesize, and it's initial data.
Also remember that string literals have to be stored in global data as well.
NOTE: Global data always takes up space in the stack; so make sure the compiler allots the script to have a liberal amount of stack space or else the stack operations can overwrite global data!
```c
int l;
void main()
{
    l = 1;
}
```

Equivalent TBC bytecode.
```asm
    call    main
    stop
main:
    pushl 1
    pushoffset 0 ;load l's address.
    storespl ;takes l's address and pops 1 into that address.
    pushl 0
    retn 4    ;return 0
```