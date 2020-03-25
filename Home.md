# Welcome to the MOO

This software provides a real-time multi-user text only server with extensions specifically designed for artists that want to experiment with crossing between the virtual world and real world.

You can create rich interactive worlds that visitors can log into remotely from anywhere in the world and communicate with each other as though they're sitting in the same room.

The design of this MOO is somewhat based on the LambdaMOO project.

* It supports Telnet and WebSocket connections, meaning you can connect to it using a command line, a web browser, or any MUD/MOO client
* It uses the Lua scripting language, commonly used for commercial game engines because it is extremely fast, while proving a high level of functionality
* In addition to the standard MOO functionality, we have the following extra features:
   * Access text data from any URL - we use this for getting real-time weather information in Brighton and mirroring it in the game world
   * Open Sound Control (OSC) support for communicating with a wide range of other software and hardware. When a user presses a button in the virtual world, you can use this to trigger events in the real world
   * Serial Port support for communicating directly with Arduino boards (or any other hardware).  You can have buttons in the real world triggering actions in the virtual world or vice versa

## Getting Started

There are two applications available to you:

* Server - a GUI application that runs a MOO server and allows you to modify it in real-time
* Daemon - a console application that runs a MOO server

If you are just getting started or want to do some major editing, such as when you're getting started, you should run the Server application.

[[images/artmoo-gui.jpg]]

When you want to deploy your MOO and have it run headless on a server then you can use the Daemon application.

The database and configuration files are the same for both applications so you can edit in the Server and copy the files to the Daemon, and vice versa.

The software compiles on Windows, macOS, and Linux and runs just run on Raspberry Pi.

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
