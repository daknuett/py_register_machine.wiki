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
        Ram * ram = newRam(50, NULL, 0);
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
    >>> r = Ram(300, registers = None, register_count = 0)
    # you can access the c-space object using
    >>> r._repr
    # reading and writing from/to the ram
    >>> r.read(0)
    0
    >>> r.write(0,5)
    >>> r.read(0)
    5
    # now in c-space
    # The shared lib is stored in memlib:
    >>> r.memlib.Ram_read(r._repr, 0)
    5

## The Processor and his memory

The `py_register_machine.core.processor.Processor` is used to automatically perform operations on your Memory,  
but in a python shell you can follow every step.

In the same shell:

    >>> from py_register_machine.core.processor import *
    >>> p = Processor(ram = r)
    # now write a little program in machine language:
    #     inc 20
    #     xor 20 21 
    >>> program = [6, 20, 27, -2]
    >>> for offset, word in enumerate(program):
    ...     r.write(offset, word)
    ...
    # So now we are able to execute a command.
    # But at first we have to set the Program Counter of the processor to the right address:
    >>> p.PC = 0
    # Now execute one command.
    # This equals one cycle of a real processor. 
    >>> p.__process__(p.PC)
    2  # This is how many words the command and his operands used
    # so what is the Program Counter now?
    >>> p.PC
    2
    # The value of word 20 is now
    >>> r.read(20)
    1
    # keep on processing....
    >>> p.__process__(p.PC)
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
      File "/home/daniel/informatik/PyRegisterMachine/py_register_machine/core/processor.py", line 352, in __process__
        self.stddef[self.db_commands[com]](self, _ptr_loc.read(ptr + 1))
      File "/home/daniel/informatik/PyRegisterMachine/py_register_machine/core/processor_functions.py", line 159, in jmp
        self.__jmp__(loc)
      File "/home/daniel/informatik/PyRegisterMachine/py_register_machine/core/processor.py", line 300, in __jmp__
        raise JMPException(str(oldloc))
    py_register_machine.core.processor.JMPException: 2
    # Wow. Is the system damaged? 
    # No. At every __jmp__ (a jmp or call command) an Exception will be raised to notify the System.
    # But if we check the Program Counter:
    >>> p.PC
    0
    # so we are able to process one cycle again:
    >>> p.__process__(p.PC)
    2
    # and check the ram
    >>> r.read(20)
    2


    # and there is yet another way to execute a command:
    >>> p.mov(p, 20, 21)
    >>> r.read(21)
    2

## Interrupts

### Interrupts in general

In general interrupts are an external or internal signal that causes the processor to react to this
signal. Every real processor has a fixed number of such signals and for every signal one Program Counter state.

If the signal reaches the processor ( and this signal is enabled) the processor sets the Program Counter to the vector of the interrupt and continues executing from there.

Usually those vectors are at the beginning of the RAM.

### Interrupts in PyRegisterMachine

Just like a real processor, `py_register_machine.core.processor.Processor` will jump to an interrupt vector address, if a signal is caused, for example by a Timer. But because PyRegisterMachine is generic the Interrupt Vectors are at the end of the flash memory and grow with every registered Interrupt to the start of the flash.

You are able to register an Interrupt manually in a python shell:

    >>> from py_register_machine.core.memory import *
    >>> from py_register_machine.core.processor import *
    >>> r = Ram(300, registers = None, register_count = 0)
    >>> f = Flash(200)
    >>> p = Processor(ram = r flash = f); p.PC = 0
    >>> i = InterruptDescriptor("foo")
    >>> p.register_interrupt(i)
    # Now we can get the Address of the Interrupt vector
    >>> p.interrupt_address_from_name("foo")
    495
    # But the size of our Flash is only 200!
    # The address is in the complete namespace,
    # to get the addrspace_inflash address we need to subtract
    # the size of the Ram:
    >>> p.interrupt_address_from_name("foo") - r.size
    195
    # so now we are able to program the interrupt vector
    # (in machine language):
    #     inc 22
    #     ret 
    >>> interrupt_program = [6, 22, 11]
    >>> for offset, word in enumerate(interrupt_program):
    ...    f.write(195 + offset, word)
    ...
    # Now we are able to interrupt the processor
    >>> p.interrupt("foo")
    >>> p.__process__(p.PC)
    # Now we get a JMPException, because the Processor jumped to the InterruptVector.
    # process the next cycle
    >>> p.__process__(p.PC)
    2
    # and check for the content of 22
    >>> r.read(22)
    1
    # but there is yet another way to raise a signal:
    # The Processor uses a socket.socketpair to handle Interrupts threadsafe.
    # So we are able to write the interrupt address to this socket
    >>> p.subthread_socket.send(bytes(hex(495), "utf-8"))
    5
    >>> p.__process__(p.PC)
    # and JMPException again
