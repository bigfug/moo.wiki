# Starting from scratch

The design of this MOO is based on the LambdaMOO project and so has some of the same limitations and system design issues.

* All the data for the MOO world is held in memory
* It doesn't support running the same world on more than one machine (so no load balancing)
* It only supports telnet (and websocket) connections
* It stores the world in a file called moo.dat

When the MOO is first created, it has just a few predefined objects and only a very basic language understanding.

On the very first telnet connection, the MOO creates the following objects by calling ObjectManager::luaMinimal()

    1 - System
    \- 0 - Root Class
     - 2 - Generic Room (an object to base the concept of 'rooms' on)
     - 3 - Wizard (a player object with full system control, placed into the Generic Room)

Every object within the world has a numerical object id, which is generally how you reference objects within the world.  

Objects usually have a parent object from which it will inherit properties and verbs.

It also adds the verb 'do_login_command' to the System object, which just returns the Wizard id to allow immediate login by the Wizard user.

Finally, it adds a basic 'eval' verb onto the Generic Room object that allows programmer users to evaluate MOO code.

All of this takes place without any user feedback, so you will find yourself with a blank telnet prompt waiting for user input.

## MOO Commands

Verb::parse() processing:

* " - built in alias for 'say'
* : - built in alias for 'emote'
* ; - built in alias for 'eval'

At this point, if you try the say or emote commands, the MOO doesn't even have code for them so you will get an error message:

    "Can anyone hear me?
    I couldn't understand that.
    :feels lonely and not understood
    I couldn't understand that.

