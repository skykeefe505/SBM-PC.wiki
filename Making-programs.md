# Making a program!

Making a program is actually not that complex! So have fun!
***
So first off, there’s currently 6 OP Codes (operation codes)
* OP_MOV 
> Moves the current register to the specified register (arg 1) and memory address (arg 2) eg. 
`instr(OP_MOV, 5,  MMIO_CONSOLE)`
***
* OP_OUT
> Outputs the specified string (arg 2) to the current register (arg 1) eg.
`instr(OP_OUT, 5, ord(‘H’))`
***
* OP_HALT
> Halts the CPU eg.
`instr(OP_HALT)`
***
* OP_LOAD
> Loads the drive specified (arg 2) to the specified register (arg 1) eg.
`instr(OP_LOAD, 1, 0)`
***
* OP_STORE
> Inop
***
