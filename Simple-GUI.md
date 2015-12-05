___The Simple GUI___ 

As many people are uncomfortable with using the command line ( _I_ cannot understand them....)  
I created a simple GUI/IDE for the register machine.

![sGUI](https://github.com/daknuett/py_register_machine/wiki/sGUI.png)

It is developed under branch `sGUI` and merged to master.

As you see it is __very__ simple. I currently do not provide filechoosers or SyntaxHL or settings.  
Manipulating the settings is done via editing the source code in `sGUI.py`.

### Specifications

The GUI is started using `python3 sGUI.py`, you may need to install `python3-tk` on your machine.

The used register machine is the same as in the script _main_.  
There is a new SFR command, as writing `ff` into `SFR` would shut down the complete IDE, too.

| value | command |
|-------|---------|
| fe    | raise `HaltException` on the next memory access. |

This will halt the machine and open a warning with the message, that a halt point has been reached.

### Usage

You start the GUI without any parameters. Everything is done inside the GUI.  

* Loading files  
Enter the Filename into the _Filename Entry_ and press the Button `Load File`
* Saving files  
Enter the Filename into the _Filename Entry_ and press the Button `Save File`
* Assembling  
The _Filename Entry_ has to contain a name, as the file will be saved before assembling it.  
Then press the _Assemble File_ Button. There should  be a popup, that says "Assembling successfull". Then you can execute the program.
* Executing the Program  
Press the `do step` Button.

