# Welcome to the MOO

The design of this MOO is based on the LambdaMOO project and so has some of the same limitations and system design issues.

* It doesn't support running the same world on more than one machine (so no load balancing)
* It currently only supports telnet and websocket connections

## Getting Started

There are two applications available to you:

* Server - a GUI application that runs a MOO server and allows you to modify it in real-time
* Daemon - a console application that runs a MOO server

If you are just getting started or want to do some major editing, such as when you're getting started, you should run the Server application.

When you want to deploy your MOO and have it run headless on a server then you can use the Daemon application.

The database and configuration files are the same for both applications so you can edit in the Server and copy the files to the Daemon, and vice versa.

## Logging In

Regardless of which application you choose to run, the MOO opens up a TCP/IP port at 1123 for Telnet connections.

In your terminal/command line, enter the following:

~~~~
telnet localhost 1123
~~~~

You should see something like:

~~~~
Trying ::1...
Connected to localhost.
Escape character is '^]'.
~~~~

You are now logged into the MOO as the Wizard player and can proceed with the tutorials.

## The Default Database

Right now, the MOO doesn't come with a database that provides any of the higher level MOO commands you might be used to for room and object creation.  The system was created from scratch and so I'm still working on a core database.  Follow the tutorials to get

## Tutorials

* [[Tutorial 1]] - Starting from scratch
* [[Tutorial 2]] - Creating objects and verbs
* [[Tutorial 3]] - Player and support classes
* [[Tutorial 4]] - Creating new rooms
