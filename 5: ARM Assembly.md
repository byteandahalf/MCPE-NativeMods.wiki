MCPE is written in C++, which can't be decompiled back to readable code, it can only be disassembled back into ARM assembly code. Because of this, you will need some ARM knowledge in order to understand the MCPE code.

## **The ARM processor**
Mobile devices such as Android and iOS devices run on an ARM processor. This processor reads all of the computer code that is run on the computer, and executes it. You can think of the processor like a bit of code:

Instructions are like functions, these aren't part of the processor, but they are in the code that the processor runs.
These are functions that will perform some sort of processor-level operation, like modifying registers.

ARM processors have 16 registers. These registers are like variables in a programming language. They hold data, such as numbers or addresses. You can set a register using the MOV instruction.

`MOV r0, #0`  
This will move the value of 0 into register 0. In ARM the destination is always the first parameter of the instruction. Parameters are separated by a comma. So this says r0 is the destination, and 0 is what you want to move into there. The # means it's a raw number. Registers in ARM are referred to with an r and then the number:  
r0, r1, r2, r3, r4, r5, r6, r7, r8, r9, r10, r11, r12, r13, r14, r15