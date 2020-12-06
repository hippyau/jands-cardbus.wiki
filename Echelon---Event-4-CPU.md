# CPU Used in Event 4 and Echelon series...

Datasheet https://www.nxp.com/docs/en/reference-manual/MCF5202UMAD.pdf

Manual https://www.nxp.com/docs/en/reference-manual/MCF5202UM.pdf

### Regarding rom entry point:

_The first longword at address 0 is loaded into the stack pointer and the second longword at address 4 is loaded into the program counter. After the initial instruction is fetched from memory, program execution begins at the address in the PC. If an access error or address error occurs before the first instruction is executed, the processor enters the fault-on-fault halted state._