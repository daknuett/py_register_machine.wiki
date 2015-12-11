# py_register_machine

_an extensible register machine for python3_

Py_register_machine is designed for information processing on a very low level.
You may use it to

* learn how an automaton works
* learn (a bit of ) assembly language
* learn how to write compilers/assemblers/linkers
* learn how to write/extend a register machine

## Why Python3?

I think, that many problems can be handled very efficiently using python.
Especially if you want to extend the engine, you may be faster using python.

___but why memory.c ?___

Some stuff, like pointer arithmetic are very hard in python. So I thought,
it would be nicer to handle this in a fast c library and use bindings to this 
library.

## How can I add more assembly directives to the engine?

__At first__ you have to write the methods for processor.Processor.
Take a look at this:

    def mov(self,_in,_out):
                _from=self.ram
                if(_in>=self.ram.size):
                        _from=self.flash
                        _in-=self.ram.size
                _to=self.ram
                if(_out>=self.ram.size):
                        _to=self.flash
                        _out-=self.ram.size
                _to.write(_out,_from.read(_in))

this is the scheme, every Processor method has: 

_read data_[, _modify data_], _write data_

The addressing is in the same name space, so accessing the ram (which also contains the registers)
and accessing the flash is done by using the same commands, the flash's name space is above the ram's name space.

If you are accessing memory, (especially if you are implementing pointers) you might have to
handle segmentation faults. The c library provides some protection against _real SIGSEGV_,
but you may face strange behaviour. So you should raise _processor.SIGSEGV_ to avoid problems
and provide some better debugging.

__After this__ you can expand the Processor's  _stddef_ dict and the dicts _tb\_commands_ (if you need 2 args), _db\_commands_ (if you need 1 arg) or the _sg\_commands_ (you may guess for how many args).

As the `assembler.Assembler` uses a `processor.Processor` to assemble the program,
you only have to edit the _assembler.Assembler.i\_commands_, if you use an argument directly from the flash.

## Block Diagram
![blocks](https://github.com/daknuett/py_register_machine/wiki/py_register_machine_blocks.png)

## Tutorials & infos

__DE__:

https://github.com/daknuett/py_register_machine/blob/tutorials/tutorials/basics_01_DE.pdf

https://github.com/daknuett/py_register_machine/blob/tutorials/tutorials/design_01_DE.pdf
