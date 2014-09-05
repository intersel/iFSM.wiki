**Welcome to the iFSM FAQ !**


# Should I use a Finite State Machine (FSM)?
Definitely Yes! ;-)

If you know nothing about FSM, please have look on these following links :
* [http://en.wikipedia.org/wiki/Finite-state_machine](http://en.wikipedia.org/wiki/Finite-state_machine)
*

# Nothing works :-(

Hereafter the things you can do to understand what is happening:

## Error messages on the console

The first thing is to activate the development tool (CTRL + MAJ + I) and click on the Console Tab.

Have a look for any error syntax messages. It is very common to forget a ',' or a '{' or '}'...

## iFSM Debug mode
You can then activate the debug mode of iFSM. For that, you have to set the 'debug' option to true, as in shown in the following example:

`$('#myButton').iFSM(aFSMDefinition,{
         debug:true
         }); ` 

The log may not be enough detailed then you can set the log level detail with the 'LogLevel' option.
* '1' only errors displayed
* '2' - errors and warnings (default)
* '3' - all

`$('#myButton').iFSM(aFSMDefinition,{debug:true,LogLevel:3}); ` 

