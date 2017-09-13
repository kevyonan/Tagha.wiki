# Intro
This article explains, in detail, a Tagha script's structure. Tagha's bytecode scripts are compiled as ".tbc" or "**t**agha **b**yte**c**ode" for short. As of this writing, a .tbc's file format only contains two parts, the file header and the body. Every tagha script holds its own global memory, stack, and instruction stream.

# .tbc header format
.tbc's header format contains all the necessary information about a script for Tagha to execute properly. Here's what data a .tbc header has in order from top to bottom, and how many bytes it takes up.

* | magic verifier - 2 byte int |
* | calculated stack size - 4 byte int |
* | amount of natives compiled to script - 4 byte int |
* | native table (if amount of natives is more than 0) |

* -| native table |
* | string size - 4 byte int |
* | native function name string - n amount of bytes (null terminator included |

* | entry point (where does main() take place?) - 4 byte int |

### Example of .tbc header coded by hand
```
0xDE, 0xC0, // magic verifier
24,0,0,0, // set stack size.
1,0,0,0, // set amount of natives!
5,0,0,0, // string size of 1st native
't','e','s','t',0, // string of 1st native with null terminator
0,0,0,0, // entry point instruction address, remember to account for natives.
```

As you can see in this example header, all the values are input as little endian. The Tagha VM verifies a script only if it has the magic verifier "**0xC0DE**" as a short integer. The next 4 bytes "`24,0,0,0,`" sets the maximum stack size of a script; the stack will be used to handle local data and the majority of operations for the Tagha VM. A functional compiler should be able to determine how much to set the stack size. A bad stack size calculation can possibly allow for a stack overflow which will be immediately handled by halting the script's execution.

the next 4 bytes "`1,0,0,0,`" of course sets the amount of natives that the script uses. How would a compiler determine what function is a native? The way I thought of it, C compilers accept and call function prototypes in individual C modules all the time and this is because they assume the linker will resolve the function references. For a C compiler targeting the Tagha VM, **any function that has a prototype and is used in any way whether the address of it is taken OR the function is called BUT the function itself is not implemented, that compiler is to assume the function is a native and should use native-oriented function opcodes**.

speaking of the natives, "`'t','e','s','t',0,`" these 5 bytes is the string literal of a compiled native. Natives are late-binded by name. When loading a script, the VM program will check the header to see how many natives does the script use, thus any compiler targeting Tagha VM will need to count the number of functions that have no code implementation as those functions will be considered natives. If the header says there's more than 0 natives, the VM will allocate memory for the script's natives string array and copy the native table from the header.

Once the native table is fully copied from the header, calling a native will require an index to access the script's native string table. (see "callnat*" opcodes in the [opcodes reference](https://github.com/assyrianic/Tagha-Virtual-Machine/wiki/Tagha's-Instruction-Set-Opcodes#call-opcodes)) The "test" native is the only existing native, so calling it would require the "callnat" opcode to have a 1st argument of "`0`" since we'll be accessing the script's native string array. The acquired native string is then searched for in the VM's registered natives map. If there's a match, the native will be called, if not, then an exception will be raised that the native isn't registered. If the native call opcode's 1st argument is larger than the size of the natives table, an out of native bound error will be raised.

Finally, after the natives table has been fully accounted for, the last 4 bytes "`0,0,0,0,`" is the entry point instruction address which will tell the script where the `main()` function starts out and begin execution from there. the 4 bytes are set as the script's instruction pointer value.

# Memory structure
As stated in the Intro, each script holds its own specially sized memory, and instruction stream. The memory is primarily used as array memory and as the stack, which is used for the vast majority of the VMs operations since the VM is a stack-based machine. The instruction stream of course is the instruction stream.

A functional compiler should be able to determine how much memory space to allocate for an individual script while the instruction stream size is calculated when you load a script. The instruction stream size is calculated by taking the number of bytes tallied from all the header data and subtracted with the total size of the script file.

In terms of a stack, like most little-endian machines, Tagha's scripts have a stack that grows downward.

If you require a more... Visual provider of all this info. Here's an image I made that pertains to all of Tagha's structure.
![Tagha's Internal Structure](https://pre00.deviantart.net/1af7/th/pre/f/2017/256/2/0/tagha_vm_internal_structure_by_assyrianic-dbn60gr.png)