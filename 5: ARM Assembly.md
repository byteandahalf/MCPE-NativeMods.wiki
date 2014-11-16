MCPE is written in C++, which can't be decompiled back to readable code, it can only be disassembled back into ARM assembly code. Because of this, you will need some ARM knowledge in order to understand the MCPE code.

## **The ARM processor**
Mobile devices such as Android and iOS devices run on an ARM processor. This processor reads all of the computer code that is run on the computer, and executes it. You can think of the processor like a bit of code:

Instructions are like functions, these aren't part of the processor, but they are in the code that the processor runs.
These are functions that will perform some sort of processor-level operation, like modifying registers.

ARM processors have 16 registers. These registers are like variables in a programming language. They hold data, such as numbers or addresses. You can set a register using the MOV instruction.

`MOV r0, #0`  
This will move the value of 0 into register 0. In ARM the destination is always the first parameter of the instruction. Parameters are separated by a comma. So this says r0 is the destination, and 0 is what you want to move into there. The # means it's a raw number. Registers in ARM are referred to with an r and then the number:  
r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15
Certain registers have different purposes, too. r13 is a stack pointer(SP), it points to the top of the stack, and as such is usually called sp in ARM code, rather than r13. r14 is the link register(LR), it holds the return address when jumping to a subroutine, so the CPU knows where to jump back. More on this later. r15 is a Program Counter(PC). This always holds the current address being executed, and it's very useful because you can write to the PC(by using MOV, for instance) to jump to an address.

The way the Link Register (r14) works is like this:  
When you want to jump to a different address, the B instruction is used, like this:  
`B 0x184A7C`  
This will jump to address 0x184A7C and start executing from there. However, this is rarely used and will not return. Instead, BL is normally used. The BL instruction beans Branch and Link, meaning that when the CPU jumps to the instruction specified, it sets the Link Register (r14) to the address of the line after the line you're on right now.  
`
; semi colons are comments    
0x000000:    BL 0x184A7C ; Branch to the address, but set the link register to the next line's addr (0x000004)    
0x000004:    MOV r1, #5 ; After the above instr is executed, the link register is set to this address and the program continues from here    
...    
0x184A7C:    MOV r2, #9 ; Sets r2 to 9 for whatever, this isn't important     
0x184A80:    MOV PC, LR ; This is a return. It copies the value of the LR (which remember is 0x000004) to the PC (which writing to the PC    
                                              ; Will set it to that address, so it basically jumps back to where we left off. Cool, huh?    
`  