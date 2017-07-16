# Introduction
this page explains how each opcode functions, what arguments they take, and how many arguments. Some opcodes take 1 arguments, 2, or none at all. In this page, I'll be giving the name and the hexadecimal opcode.

opcode format: opcode name - hex value: args or explanation.

+ `halt` - `0x00`: takes no arguments, marks the end of instruction stream and stops all execution of the VM.
+ `pushl` - `0x01`: takes 1 argument as 4 bytes and pushes it onto the data stack. example `pushl, 0xff,0x0,0x0,0x0,` pushes 255 as an int32.
+ `pushs` - `0x02`: takes 1 argument as 2 bytes and pushes it onto the data stack. example `pushl, 0xff,0x0,` pushes 255 as an int16.
+ `pushb` - `0x03`: takes 1 argument as a byte and pushes it onto the data stack. example `pushl, 0xff,` pushes 255 as an int8.
+ `` - ``:
+ `` - ``:
+ `` - ``:
+ `` - ``:
+ `` - ``: