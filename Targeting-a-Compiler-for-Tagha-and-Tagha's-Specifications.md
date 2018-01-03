# Introduction
Tagha itself, though I wish to have an official compiler for it, is not meant to be tied down to a single compiler. Similar to how C itself has many compilers for it. Tagha is only meant to be a minimal runtime that has the bare minimum computation necessary to run C code and to use such C code in an abstracted way.

Tagha itself is an oddity among virtual machines; Tagha's addressing modes are taken as a secondary byte and read depending upon the opcode and the actions it needs to take.

The reasoning behind this is to avoid the instruction decoding overhead. Real CPUs can obviously read individual bits at almost no cost but a virtual machine will take up computation time to do the same thing. Replacing decoding with retrieving a second byte to do addressing modes increases speed though it's debatable without profiling data as evidence.

To be a worthy abstracted C runtime environment, giving Tagha runtime speed is a hard requirement.

# Tagha C specification

* A compiler targeting Tagha must be able to support all or most of the C11 standard concerning runtime. (Tagha cannot do multithreading as C11 demands given its implementation and purpose unless the multithreading is through natives).
* `double` and `long double` should always be 8 bytes.
* `float` is defined as 32-bit single precision as defined by the IEEE.
* Tagha's push and pop operations manipulates the stack by 8 bytes.
* Local function data should be aligned by a 16 byte boundary. so a struct being 20 bytes requires 12 bytes of padding to reach 32 bytes.
* `long`, `size_t`, and `long long` should be 8 bytes in size.
* all binary math operations assume both operands are the same size.
* Function calling convention is through the registers first and then stack, calling convention uses registers `rds` to `rms` for the first 10 arguments, the remaining arguments can then be pushed to the stack. `rds` will contain the 1st argument up to `rms` which will contain the 10th argument.
* Function return values always return in the `ras` register (`ras` is the accumulator though general purpose). This includes return values for natives. If the return data is larger than 64-bits, then `ras`, `rbs`, and `rcs` can be used otherwise optimize to have `ras` return a pointer.
* In order to accommodate for natives, Tagha might require a `native` or `host` keyword in order to make it easier for the compiler to generate the native information in the header and/or emit native-oriented opcodes.
Example would be such as:
```c
// example.h
native int puts(const char *);
```

If the compiler is smart enough, you may not need this but my original idea was that the compiler would differentiate between natives and regular functions based on whether the function has an implementation and is used, if there's no function implementation then the compiler could assume the function is a native.
Here's a code example explaining this:
```c
// example.h again
void func1();    // func1 declared
void func2();    // func2 declared

// example.c
void func1()    // func1 implemented
{
}

int main()
{
    func1();    // func1 is declared, implemented, and invoked, compiles into function call appropriate bytecode.
    func2();    // func2 is declared and invoked but not implemented, compiles into native appropriate bytecode
}
```
* Calling convention for exported C natives is the same as normal bytecode functions, `rds` to `rms` will contain the first 10 arguments, remaining arguments are dumped to the stack.
* `argc` and `argv` are implemented in scripts but `env` variable is not implemented (see no reason to implement as of currently).

# TBCGen API for outputting Tagha bytecode
```c
struct TaghaTBC	*TBCGen_New(void);
```
- returns a pointer to an allocated TBC structure.
```c
void	TBCGen_Init(struct TaghaTBC *);
```
- Initializes a TBC pointer entirely to 0.
```c
void	TBCGen_Free(struct TaghaTBC *);
```
- frees the data of a TBC pointer.
```c
void	TBCGen_WriteHeader(struct TaghaTBC *, uint32_t stacksize, uint32_t datasize, uint8_t modeflags);
```
- sets the initial header data of the stack size, data size, and the script flags.
```c
void	TBCGen_WriteNativeTable(struct TaghaTBC *, uint32_t NativeCount, ...);
```
- writes out the native table to the TBC bytecode collection. `...` takes strings of native function names used by the script.
```c
void	TBCGen_WriteFuncTable(struct TaghaTBC *, uint32_t, ...);
```
- same as writing the native table, difference is that `...` takes a string name of the function with the instruction address offset to the bytecode function.
```c
void	TBCGen_WriteGlobalVarTable(struct TaghaTBC *, uint32_t, ...);
```
- - same as writing the native table, difference is that `...` takes a string name of the global var with the instruction address offset to the variable.
```c
void	TBCGen_WriteIntToDataSeg(struct TaghaTBC *, uint64_t intval, size_t size);
```
- appends an integer of 'n' size to the TBC's .data segment.
```c
void	TBCGen_WriteStrToDataSeg(struct TaghaTBC *, char *, size_t);
```
- appends a str of 'n' size to the TBC's .data segment.
```c
void	TBCGen_WriteOpcodeNoOpers(struct TaghaTBC *, enum InstrSet, enum AddrMode);
```
- appends an opcode and addressing mode to the TBC's instruction stream.
```c
void	TBCGen_WriteOpcodeOneOper(struct TaghaTBC *, enum InstrSet, enum AddrMode, uint64_t oper1, uint32_t *offset);
```
- appends an opcode, addressing mode, and eight-byte operand (offset is only required for the RegIndirect addressing mode, otherwise pass NULL) to the TBC's instruction stream.
```c
void	TBCGen_WriteOpcodeTwoOpers(struct TaghaTBC *, enum InstrSet, enum AddrMode, uint64_t, uint64_t, uint32_t *);
```
- appends an opcode, addressing mode, and eight-byte operand and eight-byte second operand (offset is only required for the RegIndirect addressing mode, otherwise pass NULL) to the TBC's instruction stream.
```c
void	TBCGen_WriteNativeCall(struct TaghaTBC *, enum AddrMode, uint64_t, uint32_t *, uint32_t);
```
- appends an addressing mode, an eight-byte operand as the native index, and arg count to the native call (offset is only required for the RegIndirect addressing mode, otherwise pass NULL) to the TBC's instruction stream.
```c
void	TBCGen_ToFile(struct TaghaTBC *, FILE *);
```
- After you've completed filling up the TBC struct data, dump all that data to a FILE pointer.