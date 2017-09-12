Welcome to the Tagha Virtual Machine wiki! _Wiki is **WIP**_

## Purpose:
Tagha's purpose is to be an embeddable scripting engine for C/C++ programs by using unmodified C as a compiled scripting language. Though C is fairly low level to be used for scripting, Tagha is to be a good alternative to running a C plugin architecture via dynamically loaded .so/.dll's, especially with the advantage of being able to run C code without having to recompile the .so/.dll for different OSs. The plan is to use a C compiler's backend to generate and run bytecode on this VM.

## Why?:
Three reasons why Tagha exists!

Reason 1: so far, the only C interpreters (that I currently know of) are **CINT**, **PicoC**, **TCC [1]** and **Ch**:
- The problems with CINT is that it's old, clunky to use, outdated, and deprecated.
- PicoC is good but its problem is that it uses old-school interpreting (just runs literal code) instead of compiling to bytecode which would allow it to execute faster.
- The problem with Ch is that, though it's embeddable and updated, it's proprietary and it's unknown how it interprets code; as the usual problem with proprietary code, you don't know what code it could contain and there's no telling what security issues Ch could possibly have; not to mention that proprietary code shuts out enthusiastic individuals or groups from contributing to the software. **UPDATE**: I read on the Ch's developers website that Ch also interprets source code directly, doesn't use a bytecode machine!
- **[1]** - Tiny C Compiler, it can compile and run scripts for testing but it can't be embedded the same way a scripting system can be.

Reason 2: I've always wanted to create a useful, open-source piece of software for many to use and one of my particular interests happens to be computer languages, so why not make a scripting engine?

Reason 3: To learn from making a scripting engine from scratch. If polished good enough, Tagha can hopefully be used in education to teach about virtual machines, scripting engines, and/or embedding for educational use!

The goal for TaghaVM is to...
+ 1. be a new and modernly optimized piece of software.
+ 2. have the clear execution speed advantage bytecode interpreters have over traditional interpreters.
+ 3. be open-source and open for anyone who wants to improve Tagha.
+ 4. be an example of how to do a minimal scripting system.

### Features
* floats and doubles supported by converting integers to floating point data by its bits. For example, "5.0f" is '0x40a00000' or '1084227584' in terms of its bits if it were a 4-byte int. I usually use hexadecimals but decimal numbers work just as good. The giant numbers are then transformed into floating point via type-punning by a single union singleton.
* uses computed gotos (the ones that use a void\*) which is 20%-25% faster than a switch {[citation](http://eli.thegreenplace.net/2012/07/12/computed-goto-for-efficient-dispatch-tables)}.
* Tagha is "32-bit" as the numerical memory addresses are 32-bit.
* The stack can be used to store global data and local. The Stack has opcodes that allows you random access to arbitrary areas of the stack.
* has integer and float supported arithmetic, (un)conditional jumps, comparison operations, ~~SIMD operations~~, and stack and memory manipulations. By default, the arithmetic is always 4 bytes because in C, integers are always promoted to the largest width.
* ~~call stack for functions. Supports function calls from function calls! (unless you overflow the call stack...)~~ Call stack has been merged into the overall Stack. When you do a function call, a new stack frame is created. You can use the loadsp/storesp opcodes to load/store function argument/parameter data. Returning destroys the stack frame as usual.
* It's Turing Complete!
* VM is 'little-endian' except for bytecode headers.

[Tagha Opcodes Article](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes)

[How to Embed Tagha](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Embedding-Tagha-to-your-Application!)

[Tagha API Reference](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-API-Reference)

[Tagha Script Structure](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha-Script-Structure)

![Tagha's Internal Structure](https://orig13.deviantart.net/47ad/f/2017/254/4/9/tagha_vm_internal_structure_by_assyrianic-dbn60gr.png)