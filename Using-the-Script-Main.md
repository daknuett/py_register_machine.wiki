__The file__ `main.py` is a _ready to use_ register machine.

Currently the processor definition `old_processor.def` consists of a Flash with the size _1000_, a Ram with the size _400_ and 12 registers.
The registers serve the following functions:

| Register Index | Function |
|--------------|----------|
| 0 | standart register |
| 1 | standart register |
| 2 | output register to `/dev/stdout`|
| 3 | Special Function Register (_SFR_)  |
| 4 | standard register |
| . | " |
| 9 | standard register |
| 10 | IO register: LCD putc |
| 11 | IO register: LCD cursor |

The LCD registers  are used by the module `basic_graph`.  
It uses the default Processor of branch `current`.   

The processor definition of `new_processor.def` (used in `stddef.inc`) has the following layout:   

| Register Index | Function |
|--------------|----------|
| 0 | standart register |
| 1 | standart register |
| ... | " |
| 18 | Special Function Register (_SFR_)|
| 19 | IORegister( _GIFR_) |
| 20 | IORegister( _T0TSR_) |
| 21 | Outputregister( _out1_)|


___Usage___:

`python3 main.py  <filename> <processor definition file>`

* at first you have to generate a processor definition for your assembler: `python3 main.py procdef prc.def`
* then you are able to assemble a file: `python3 assemble.py -p prc.def -f test.asm -o test.flash`
* and finally execute it: `python3 main.py execute test.flash`

___SFR Commands___:

| number | function |
|--------|----------|
| ff | halt the machine |
| 04 | print the number in 0 as an integer |
| 05 | dump the ram |
| 06 | execute a final mainloop for the LCD |
| fe | stop executing (without shutting down the engine) |

### stddef.inc

The file `old_stddef.inc` provides some usefull definitions:

* register aliases: 
 * std registers are `r[0-7]` 
 * the _Special Function Register_ is `SFR`
 * the output register is `out1`
 * the LCD registers are `LCD_chr` and `LCD_cur`
* Memory constants:
 * `RAMEND_HIGH` is above the last `RAM` block
 * `RAMEND_LOW` is the first `RAM` block 

The new `stddef.inc`( = `new_stddef.inc`) provides this definitions:

* register aliases: 
 * std registers are `r[0-17]` 
 * the _Special Function Register_ is `SFR`
 * the output register is `out1`
 * the Interrupt registers are `GIFR` (Global Interrupt Flag Register) and `T0TSR` (Timer 0 Time Set Register)
* Memory constants:
 * `RAMEND_HIGH` is above the last `RAM` block
 * `RAMEND_LOW` is the first `RAM` block 


### LCD like graphics
___LCD does only work with `old_stddef.inc` and `old_processor.def`!___

By default a LCD like graphic interface is provided.  
It is based on the `tkinter.Canvas` object.  
The setup is done automatically, by writing to `LCD_chr` and `LCD_cur` characters can be displayed. 
An example is `assembly/basic_graphic_test.asm`. By default no colours are provided, but this can be implemented fast.

![LCD like graphics example](https://github.com/daknuett/py_register_machine/wiki/py_register_machine_lcd.png)
