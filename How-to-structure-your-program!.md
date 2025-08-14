It may sound complex, but all the processing is done in the main script!
Here's an example that prints "Test" on the display:  

    instr(OP_MOV, 5, MMIO_CONSOLE)
    instr(OP_OUT, 5, ord('T'))
    instr(OP_MOV, 5, MMIO_CONSOLE)
    instr(OP_OUT, 5, ord('E'))
    instr(OP_MOV, 5, MMIO_CONSOLE)
    instr(OP_OUT, 5, ord('S'))
    instr(OP_MOV, 5, MMIO_CONSOLE)
    instr(OP_OUT, 5, ord('T'))
    instr(OP_HALT)


As you can see, each instruction starts with 'instr' and the OP code follows.  
The OP_OUT instruction is followed by the register it's going to output to and then the **single** character that the result will be.  
The OP_MOV instruction is followed by the register to move to, and then the memory address that you want to move to of the register.  
Make sure to always HALT the CPU after your program!  

***
If you want to write something on line 2, it would be like this:
    instr(OP_MOV, 5, MMIO_CONSOLE)
    instr(OP_OUT, 5, ord('t'))
    instr(OP_OUT, 5, ord('e'))
    instr(OP_OUT, 5, ord('s'))
    instr(OP_OUT, 5, ord('t'))
    instr(OP_OUT, 5, ord('1'))
    instr(OP_MOV, 6, MMIO_CONSOLE)
    instr(OP_OUT, 6, ord('t'))
    instr(OP_OUT, 6, ord('e'))
    instr(OP_OUT, 6, ord('s'))
    instr(OP_OUT, 6, ord('t'))
    instr(OP_OUT, 6, ord('2'))
    instr(OP_HALT)
Because registers 5-31 are the display buffer (eg. register 5 = line 1)

