**Welcome to the iFSM FAQ !**


# Should I use a Finite State Machine (FSM)?
Definitely Yes! ;-)

If you know nothing about FSM, these following links may help to fix that:
* [http://en.wikipedia.org/wiki/Finite-state_machine](http://en.wikipedia.org/wiki/Finite-state_machine)
* [http://en.wikipedia.org/wiki/UML_state_machine](http://en.wikipedia.org/wiki/UML_state_machine) - UML State machine
* [http://www.bennadel.com/blog/2242-treating-user-interface-ui-widgets-like-finite-state-machines.htm](http://www.bennadel.com/blog/2242-treating-user-interface-ui-widgets-like-finite-state-machines.htm) - a good explanation on using state machine to manage UI interface
* [https://engineering.purdue.edu/ece362/Refs/Pld/pal_state.pdf](https://engineering.purdue.edu/ece362/Refs/Pld/pal_state.pdf) - State Machine Design
* [http://www.ibm.com/developerworks/library/wa-finitemach1/](http://www.ibm.com/developerworks/library/wa-finitemach1/) - how to design a widget with a FSM
* [http://www.objectmentor.com/resources/articles/umlfsm.pdf](http://www.objectmentor.com/resources/articles/umlfsm.pdf) - UML Tutorial: Finite State Machines
* [http://tech.pro/blog/1402/five-patterns-to-help-you-tame-asynchronous-javascript](http://tech.pro/blog/1402/five-patterns-to-help-you-tame-asynchronous-javascript): compare different approach to design asynchronous behaviour, ending with the use of a FSM.
* [http://madebyevan.com/fsm/](http://madebyevan.com/fsm/) - draw your FSM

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

## Is there an defined "id" for the DOM objects linked to an iFSM?
If not, the FSM may have curious behaviour...
So have a look to verify that you set the id as:
`<button **id="myButton"**>Click Me</button>`