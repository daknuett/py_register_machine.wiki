# Understanding PyRegisterMachine
This page will help you to understand the fundamentals of the _PyRegisterMachine_

## Memory -- `c-space` and `python-space`

Memory in `c-space` is the real representation of the memory in your real x86-ram.
To understand what happens if a command reads or writes to your RegisterMachine's 
Memory (Register or Ram or Flash) you should take a look at the `c-space` representation:

Place a file `test.c` in the directory `py_register_machine/c_src` and insert the following code:

    #include"memory.c"
    /*
     People will hate me for including a .c file but it just the easiest way to get all 
     definitions from "memory.c" and it avoids a mess with linking and headers for now.
    */

    int main(void)
    {
        // read the first word
        printf("Ram_read(ram, 0): %d\n",Ram_read(ram, 0));
        // write the first word
        Ram_write(ram, 0, 5);
        // read that word again
        printf("Ram_read(ram, 0): %d\n",Ram_read(ram, 0));


        printf("Ram_read(ram, 50): %d\n",Ram_read(ram, 50));
        Ram_write(ram, 59, 7);
        printf("Ram_read(ram, 50): %d\n",Ram_read(ram, 50));

        delRam(ram);

    }

At first everything works just like expected:  
You read a `0` from word `0` and after writing a `5` you read a `5`.   
But why is there a `7` at word `50` after writing a `7` to word `59`?  
The answer is really short: this is a memory protection. Because people might  
mess around with memory addresses this protection avoids `SIGSEGV`.

If you take a look at the implementation of `Ram` (actually `struct _Ram`) ( memory.c:282),   
you can see that a `Ram` object consists of

* An one dimensional `int` array called `mem`:   
  This is the actual representation of the memory.  
  Because it is of type `int`, the size of a word depends on your Operating system:   
  If you are using a 64bit System it a word will be 64bit long.
* A `size_t` variable called `memsize`:   
  This variable holds the total length of your ram (including the registers)
* An array of `Register *`:   
  The Registers are a part of the ram.
* The `regs_coung: unsigned int`:   
  Number of registers, the size of `mem` is `memsize - regs_count`.

The Flash is represented in just the same way, just the Registers are missing. 

The `python-space` is using hand-written wrappers using `ctypes` to use the `c-space` objects.

In a `python3-shell` you are able to play with both the python and c objects:

    >>> from py_register_machine.core.memory import *
    >>> r = Ram(300)
    # you can access the c-space object using
    >>> r._repr
    # reading and writing from/to the ram
    >>> r.read(0)
    0
    >>> r.write(0,5)
    >>> r.read(0)
    5