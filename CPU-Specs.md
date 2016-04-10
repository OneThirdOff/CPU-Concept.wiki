## Base CPU definition
8bit databus  
16bit adressbus (currently not in use)  
2 one-bit data-registers  
256byte program-memory  

## CPU Registers
register0:  
register1:  
adress:  
temp:  
counter:  
instruction:  

## CPU flags
Overflow:  
Underflow:  
Halt:  

## Instructionset
### See Instructions-page for usage.
NoP - No Operation.  
LOAD [Register number] [Data] - Loads the Data in to the register  
SAVE [Register number] - Saves the Temporary-register to the register  
READ [Register number] - puts the register into the temp-register  
ADD - Adds register 0 and 1 and stores the sum in the temp-register  
SUB - Subtracts register 0 and 1 and stores the sum in the temp-register  
MUX - Multiplies register 0 by 1 and stores the sum in the temp-register  
DIV - Divides register 0 by 1 and stores the sum in the temp-register  
SHL [Register number] [number of shifts] - Bitwise-shifts the register by a number of hops to the left  
SHR [Register number] [number of shifts] - Bitwise-shifts the register by a number of hops to the right  
DEC [Register number] - Reduces the register by one if possible. Leaves at 0 if not.  
INC [Register number] - Increments the register by one if possible. Leaves at 255 if not.  
CDE - Reduces the counter-register by one if possible. Leaves at 0 if not.  
CIN - Increments the counter-register by one if possible. Leaves at 255 if not.  
WAIT - for now does nothing.  
RST - Resets the cpu clearing memory and registers.  
HALT - Halts the cpu, and ends the program. (for now needed to exit)  
RUN - run the program  