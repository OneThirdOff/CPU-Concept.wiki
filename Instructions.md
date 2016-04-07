## How to use
Starting up the program loads the interpreter. From here you can enter code and after a RUN it will run the written program.

## Instructions and how to use them
> NoP : NOP  
> NoOperation, waits one cycle then resumes  


> LOAD : LOAD 0 23  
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
> Shift register0 to the right 1 time


> WAIT : WAIT  
> Wait for input (not implemented)


> HALT : HALT  
> Halts the cpu, thus ending the program. For now the only way to exit the program.