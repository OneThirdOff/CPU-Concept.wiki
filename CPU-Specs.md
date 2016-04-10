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
NoP - NoOperation  
LOAD - Load data in to register  
SAVE - Save temp-register to register  
READ - Read from register into temp  
ADD - Add register0 and register1  
SUB - Subtract register1 from register0  
MUX - Multiply register0 by register1  
DIV - Divide register0 by register1  
SHL - Shift left the register  
SHR - Shift right the register  
WAIT - Wait for input (not implemented)  
RST - Resets the cpu and clears the memory and registers  
HALT - Halts the cpu  