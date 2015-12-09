On branch `output_registers` (and merged) are the new generic input/output registers.

The IOregisters work with callbacks. On read and write access a user defined function is called. For example they can be used to

* access files
* emulate a hard disk
* send data into the internet
* communicate with front end programs
* communicate with the OS or other register machines
* get user input
* access virtual hardware

The handles `memory.IO_FUNCT_READ` and `IO_FUNCT_WRITE` are used to generate the callback functions.

By writing special callback functions you can emulate nearly unlimited hardware or create networks.

This is a layer diagram of the Generic IO Registers.  
Note, that the Reading/Writing Environment Values is done via callback functions.

![layers](https://github.com/daknuett/py_register_machine/wiki/IO_Register_layers.png)
