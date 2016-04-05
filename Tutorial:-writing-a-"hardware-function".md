__As you may have seen__ there is one "hardware function" already implemented: 
_writing data to files_.

But this writes the value of the register just as an _ascii_ letter.

So very usefull for debugging and proper output would be a function to print integers as _integers_ and not as _characters_.

So here is how to write a "hardware function", a function, that is implemented in the virtual machine's "hardware".

___1. Define what to do___

The easiest way of writing a hardware function is to add a __Special Function Command__ for the __Special Function Register__ (_SFR_).

This means, that on every write to the _SFR_ the engine will try to execute a function. This function is identified by the value in the _SFR_, you can add commands by using the _memory.Ram.add\_SFR\_callback_ method.

So what we want to do is:

* print an integer to stdout  

* the integer is stored in a register (let's say __0__)  

* by writing a value to the _SFR_ (by default at __3__) the function will be executed.  


___2. Write the callback___

The _ctypes_ module supports a way of handling callbacks: you can generate __c callables__ from __python callables__.

In the _memory_ module there is a predefined handle called __SFR_COMM__ which generates a function like this:

    void * function(void)

you can call it:

    def my_py_funct():
        print("foo")
    my_c_funct=SFR_COMM(my_py_funct)

this `my_c_funct` can be called from our library.

But there is a problem: _C_ does not support _methods_! 

This means, that we have to write a __nested function__: a function inside a class.

The easiest way of doing this is to write it inside the `__init__` function.

    class Ram(object):
        def __init__(self,*args):
            # ...
            def hw_print_int():
                print(self.read(0))

So this is our nested function and we can access `self`.

___3. Tell the engine what to do___

Now we have to tell the engine hat to do, if somebody writes a value into __3__.

You only need to add the command:

    # inside Ram.__init__
    self.add_SFR_callback(0x04,SFR_COMM(hw_print_int))

So now every time you write `0x04` into your _SFR_ it will print the content of `0`.

That's it! 

Example for printing something:

    ; my SFR is in 0x3.
    ; load 5 into 0
    ldi 5 0
    ldi 04 3
    ; now it will be printed.

The finished work is in branch `hw_print`.

__On 12.11.2015__ (DD.MM.YYYY) `hw_print` has been merged to `master`, as it is so usefull.