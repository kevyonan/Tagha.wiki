# Introduction
this page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, or none at all. In this page, I'll be giving the name and the hexadecimal opcode.

opcode format: opcode name - hex value: args or explanation.

+ `halt` - *0x0*: takes no arguments, marks the end of instruction stream and stops all execution of the VM.
+ `pushq` - *0x01*: 1 argument: 8 bytes, pushed onto stack. example `pushq, 0xff,0,0,0,0,0,0,0,` pushes 255 as an int64.
+ `pushl` - *0x02*: 1 argument: 4 bytes, pushed onto stack. example `pushl, 0xff,0,0,0,` pushes 255 as an int32.
+ `` - ``:
+ `` - ``:
+ `` - ``:
+ `` - ``:
+ `` - ``: