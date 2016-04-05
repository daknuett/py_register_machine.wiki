Here is a list of the most important core directives

| mnemonic  | \<a\>  |\<b\>   |description   |  
|---|---|---|---|
| mov  | a  | b  | move the content of a to b  |
| add  | a  | b  | add the content of a to  the content of b, store in b |
| addi  | a  | b  | add a to the content of b, store in b  |
| sub | a | b | subtract the content of b from the content of a, store in b |
| subi | a | b | subtract the content b from a, store in b |
| ldi | a | b | load a into the content of b |
| mul | a | b | multiply the content of b with the content of a, store in b |
| div | a | b | divide the content of a by the content of b, store in b |
| inc | a | - | increase a (a++) |
| dec | a | - | decrease a (a--) |
| neg | a | - | a =  a * (-1) |
| jmp | a | - | jump to the address a |
| pjmp | a | - | jump to the address specified in a |
| jne | a | b | if a != 0, jump to b |
| jeq | a | b | if a == 0, jump to b |
| jgt | a | b | if a > 0, jump to b |
| jge | a | b | if a >= 0, jump to b |
| jlt | a | b | if a < 0, jump to b |
| jle | a | b | if a <= 0, jump to b |
| or | a | b | b = a \| b |
| xor | a | b | b = a ^ b |
| and | a | b | b = a & b |
| mod | a | b | b = a % b |
| call | a | - | go to the address a and execute, then jump back to this address |
| ret | - | - | return from call |
| fdump | - | - | save the flash |

___Important___: __all__  and __only__ the code blocks, that are __call__ ed have to be ended using __ret__! 

There are also `pjgt`, `pjlt`, `pjle`, `pjge`, `pjeq`,... for jumping to pointers and   
the immediate `ori`, `xori`, `andi` and  `modi`.

**On branch _push_ (and merged)**:

| mnemonic | \<a\> | \<b\> | description |
|-----------|---|---|-------------|
| push | a | - | push the content of the register _a_ to the _hardware stack_ of _a_ |
| pop | a | - | pop from the _hardware stack_ of _a_ into _a_ |

**On branch _current_ and merged**(after 12.11.2015):

| mnemonic | \<a\> | \<b\> | description |
|-----------|---|---|-------------|
| movp | a | b | move the content of a to the memory specified in b (-> b is a pointer)|
| pmov | a | b | move the content of the memory specified in a to b |
| mov | (a) | b | alias of `pmov` |
| mov | a | (b) | alias of `movp` |

**directives**

| directive | \<a\> | \<b\> | description |
|-----------|-------|-------|-------------|
| .set | a | b | set a memory block at the current address to b and define the static symbol a pointing to this address |
| .string | a | "b" | set the following memory blocks to the null terminated string b and and define the static symbol a pointing to the first address of the string |

And other directives / mnemonics will be added!


### Preassembled Arithmetics

To easily process memory access, for example at function calls I have added a way to process 
arithmetics _at compile time_. These are python3 code and have to be set in brackets `[` and `]`.    
For example:

    ; to get the second param of a function
    ; int(str,int) converts the string ``str'' to an int with base ``int''
    ; RAMEND_LOW is the preprocessor macro for the first ram address
    ; The current preprocessor needs  the spaces to recognize the command 
    ; RAMEND_LOW is hex.
    ldi [ int(" RAMEND_LOW ",16)+1] r0
    pmov r0 r1

Example: calculate the size of RAM

    ldi [ int(" RAMEND_HIGH ",16) - int(" RAMEND_LOW ",16)] r1
    ; size of RAM now in r1

