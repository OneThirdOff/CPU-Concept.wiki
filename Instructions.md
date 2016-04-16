## How to use
Starting up the program loads the interpreter. From here you can enter code and after a RUN it will run the written program.

## Instructions and how to use them
> NoP : NOP  
> NoOperation, waits one cycle then resumes  

> MOV: MOV 23 A  
> Loads in to the A-register

> SAVE : SAVE B  
> Save temp-register to the B-register

> READ : READ A  
> Read from the A-register into temp

> ADD : ADD  
> Add A and B-register, stores result into temp

> SUB : SUB  
> Subtract A from B-register, stores result in temp

> MUX : DIV  
>  Multiply A-register by B-register

> DIV : DIV  
> Divide A-register by B-register

> SHL : SHL A 2  
> Shift A-register to the left 2 times

> SHR : SHR B 1  
> Shift B-register to the right 1 time

> DEC : DEC B  
> Reduces the B-register by one if possible. Leaves at 0 if not.

> INC : INC A  
> Increments the A-register by one if possible. Leaves at 255 if not.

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
load 22 A  
load 7 B  
div  
save A  
halt  
  
run  

This wil run, and you will be asked to dump registers. A yes to that question will output this:
> Program counter: 10     Instruction: 255  
> Adress: 0       Adress in range: True  
> A: 3dec         B: 7dec        Temporary register: 3  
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