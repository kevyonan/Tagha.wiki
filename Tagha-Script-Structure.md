# Intro
This article explains, in detail, a Tagha script's structure. Tagha's bytecode scripts are compiled as ".tbc" or "**t**agha **b**yte**c**ode" for short. As of this writing, a .tbc's file format only contains two parts, the file header and the body. Every tagha script holds its own global memory, stack, and instruction stream.

# .tbc header format
.tbc's header format contains all the necessary information about a script for Tagha to execute properly. Here's what data a .tbc header has in order from top to bottom, and how many bytes it takes up.

* magic verifier - 2 bytes
* calculated stack size - 4 bytes
* amount of natives compiled to script - 4 bytes
* native table (if amount of natives is higher than 0)

* -native table
* string size of native name - 4 bytes
* native function name string - n bytes (null terminator included)

* amount of functions compiled to script - 4 bytes
* function table (if function amount is higher than 0)

* -function table
* string size of function name - 4 bytes
* function name string - n bytes (null terminator included)
* number of parameters the function takes - 4 bytes
* function address of function - 4 bytes

* amount of global variables compiled to script - 4 bytes
* data table (if global variables count is higher than 0)

* -data table
* string size of global variable name - 4 bytes
* global variable name string - n bytes (null terminator included)
* stack address the global variable resides at - 4 bytes
* amount of bytes the global variable takes up - 4 bytes
* initialization value of global variable - n bytes

* entry point (where does main() take place?) - 8 bytes
* safe mode and debug mode boolean flag - 1 byte
* instruction stream - n bytes

Here is the format as colored image!
![Tagha Script File Structure](https://pre00.deviantart.net/5501/th/pre/f/2017/300/7/d/tagha_script_file_structure_by_assyrianic-dbrxf28.png)

# Memory structure
As stated in the Intro, each script holds its own specially sized memory, and instruction stream. The memory is primarily used as array memory and as the stack, which is used for the vast majority of the VMs operations since the VM is a stack-based machine. The instruction stream of course is the instruction stream.

A functional compiler should be able to determine how much memory space to allocate for an individual script while the instruction stream size is calculated when you load a script. The instruction stream size is calculated by taking the number of bytes tallied from all the header data and subtracted with the total size of the script file.

In terms of a stack, like most little-endian machines, Tagha's script stack grows downward.

If you require a more... Visual provider of all this info. Here's an image I made that pertains to all of Tagha's structure.
![Tagha's Internal Structure](https://pre00.deviantart.net/8fb6/th/pre/f/2017/300/8/0/tagha_vm_internal_structure_by_assyrianic-dbn60gr.png)