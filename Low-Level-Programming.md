# Data Type  
## Byte  
8-bit memory  
```  
high_byte_of : T->Byte  
# get highest byte of argument  
low_byte_of : T->Byte  
# get lowest byte of argument  
```  
## Address  
32-bit memory address  
```  
address_of : T->Address  
value_of : Address->T  
```  
## Instruction  
assembly instruction  
```assembly  
$JMP 0x600  
```  
`execute : Instruction->Error`
## Vector  
continuous-memory vector  
```  
Vector vector
:= [Number] x y [String] s t u  
```  