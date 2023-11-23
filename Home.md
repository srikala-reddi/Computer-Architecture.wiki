
## PROGRAM COUNTER
The stored-program idea is a fundamental concept in computer architecture. It suggests that both program instructions and data can be stored in the computer's memory. To do this, there must be a way to keep track of the memory address of the current instruction being executed. 

This is accomplished by the program counter (PC), a register—a compact, quick storage area inside the CPU It holds the memory address of the next instruction to be fetched and executed.

After an instruction is fetched, the program counter is typically incremented to point to the next memory address. Different architectures may use slightly different terms, such as "instruction pointer" or "instruction address register," but the core functionality remains the same.

The program counter is not explicitly one of the registers (x0 to x31) in RISC-V. Instead, the program counter is managed by the control logic of the processor.

## STACK POINTER (x2)
A procedure in RISC-V has a fixed number of registers (eight argument registers x10-x17). When a function requires more registers than are available, certain registers may be temporarily "spilled" onto the stack to make room for further computations. The stack is used to allocate space for local variables, creating a "stack frame" for each function. This allows functions to have private, temporary storage without interfering with others.

stack—a last-in-first-out **(LIFO)** queue.

A stack needs a pointer to show where the next procedure should place the registers to be placed or where old register values are found. In RISC-V, the stack pointer is registered **x2**, also known by the name **sp**. Adjusting the stack pointer facilitates the allocation and deallocation of space for registers during function calls. The stack pointer is adjusted by one doubleword (typically 8 bytes in RISC-V) for each register that is saved or restored. 

Placing data onto the stack is referred to as a **"push"** operation. This involves storing data, such as register values, at the memory location pointed to by the stack pointer. Decrements the current stack pointer and stores data to the stack.

Removing data from the stack is referred to as a **"pop"** operation. This involves retrieving data from the memory location pointed to by the stack pointer and adjusting the stack pointer accordingly. Reads the data from the stack and increments the current stack pointer.

![push](https://github.com/srikala-reddi/Computer-Architecture/assets/105665434/464d3dc5-8c6c-4603-94a3-6bc5ac61dc41)
![pop drawio](https://github.com/srikala-reddi/Computer-Architecture/assets/105665434/3bbc7505-62ab-42fc-857e-f14ea3c8060d)
