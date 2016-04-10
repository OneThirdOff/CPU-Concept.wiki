## How to use
Starting up the program loads the interpreter. From here you can enter code and after a RUN it will run the written program.

## Instructions and how to use them
> NoP : NOP  
> NoOperation, waits one cycle then resumes  

> LOAD : LOAD 23 0  
> Loads in to register0

> SAVE : SAVE 1  
> Save temp-register to register1

> READ : READ 0  
> Read from register0 into temp

> ADD : ADD  
> Add register0 and register1, stores result into temp

> SUB : SUB  
> Subtract register1 from register0

> MUX : DIV  
>  Multiply register0 by register1

> DIV : DIV  
> Divide register0 by register1

> SHL : SHL 0 2  
> Shift register0 to the left 2 times

> SHR : SHR 1 1  
> Shift register1 to the right 1 time

> DEC : DEC 0  
> Reduces register0 by one if possible. Leaves at 0 if not.

> INC : INC 0  
> Increments register1 by one if possible. Leaves at 255 if not.

> CDE  
> Reduces the counter-register by one if possible. Leaves at 0 if not.

> CIN  
> Increments the counter-register by one if possible. Leaves at 255 if not.

> WAIT : WAIT  
> Wait for input (not implemented)

> RST : RST  
> Resets and clears the memory and registers.

> HALT : HALT  
> Halts the cpu, thus ending the program. For now the only way to exit the program.

## Sample program
load 22 0  
load 7 1  
div  
save 0  
halt  
  
run  

This wil run, and you will be asked to dump registers. A yes to that question will output this:
> Program counter: 10     Instruction: 255  
> Adress: 0       Adress in range: True  
> Register 0: 3dec        Register 1: 7dec        Temporary register: 3  
> Overflow: False         Underflow: False  
> Dumping memory:  
> 0100:1601:0107:0702:00ff:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000  
> 0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000  
> 0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000  
> 0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000  
> 0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000  
> 0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000  
> 0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000  
> 0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000:0000  
> 0000:0000:0000:0000:0000:0000:0000:0000  
> System halted.  
Register 0 now holds 3 (as expected), as the cpu only know whole numbers so far.