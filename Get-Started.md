## Compiling

Compile the shared library (the only compiled part) using `make`.

Then you are done with compiling!

## First tests

Every `.py` file has his own test section. You may want to run
    
    python3 assembler.py

this will assemble the code in `test.asm` and execute it.
If you take a look at test.asm, you see, that a definition file
is included and another assembly file is imported. 

You can add own code to `test.asm` or to `fib.asm`,
but the main scope is to write your very ow programs.

## Debugging

There are a few things, that can go wrong, but python makes it easy to 
debug it. Adding `print` statements in `processor.py` or `assembler.py`
will help you.

## Errors

When you find bugs in the code you may send me a pull request,
but think of this: often the assembly code you write is not perfectly correct!

## Working

You can assemble programs using `assemble.py`.

Usage of assemble.py:

    python3 assemble.py -p <processor definition> -f <assembly file> [-o output file]

Then you can use the generated flash file to execute it on a processor.
(__Warning__: you _have to_ use the assembler with the same processor as for the execution)

You may take a look at https://github.com/daknuett/py_register_machine/wiki/Using-the-Script-Main for more infos about using the assembler and the _ready to go_ register machine.

