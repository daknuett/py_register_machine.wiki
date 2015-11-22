# 1 Problems with the Engine

__If you__ are expanding the engine you may face several problems:

___SIGSEGV___ on calling Functions:

If your engine is calling a python callback it crashes with  
* SIGSEGV and it tells you the core has been dumped
* _A stranger error_ and the core has been dumped  

They are both result of the python garbage collection.  
As python removes unused (and maybe not so unused) stuff it will remove your c_callables!  
This is the reason for variables like `basic_graph.BasicGraphics.store_to_protect_against_garbage_collection`.
You will have to store every element!!

# 2 Problems with the Assembler

___Assembler directives or mnemonics___ not recognized by the assembler

There are two explanations for this:

* The directive or mnemonic is just not implemented!  
You are welcome to implement it and send a pull request.
* The processor you are using does not support the mnemonic.  
As the `processor.Processor` is a __generic__ processor you may need to set the mnemonics manually. You can do this in the constructor: `p=Processor(tb_commands={0x1:"add",0x2:"sub",0x3:"mov"})`.

___Remembering the memory addresses is too complex___

To avoid "raw addressing" you can use the "Preprocessor". Usually the Preprocessor is called automatically.  
You are able to define symbols using the `#define` statement. For example:

    #define out 2
    ldi 'f' out
is preprocessed to

    ldi 'f' 2
To include your definitions from a file you can use the `#include` statement:

    ; file test.inc
    # define foo 5
    # define out 2

    ; in file test.asm
    #include"test.inc"
    ldi 'f' foo
    mov foo out

To __Import__ some code (currently no linker is provided) you __have to__ use the `#import` statement:
This will append the code __after__ the current file!

    ;file stuff.asm
    foo:
    ldi 'f' 2
    ldi 'o' 2
    ldi 'o' 2
    ret

    ; file main.asm
    #import"stuff.asm"
    call foo
    ldi a 2
    ldi ff 3
