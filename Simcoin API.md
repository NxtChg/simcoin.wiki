# Introduction

Simcoin library (simcoin.dll) is the main workhorse of the system.

It is built on top of the [[Simcore API]] and provides its own API in the form of "commands" or "events".

The library has the following functions:

* ```sim_start(mode, version, events_cb)```
* ```sim_send(command)```
* ```sim_stop()```

This interface is extremely simple, yet very flexible and it supports transparent API versioning, similar to DirectX, only better.

**mode**

It can be "client", "server" or any other string (in which case the library will be in a "neutral" mode).

**version**

When your application calls sim_start() it provides the API version number it was compiled for. Then the library can route all the commands through a layer of glue code, which will provide backward compatibility for this particular version.

This is important, because it allows applications to use the latest version of Simcoin library without the need to recompile.

**events_cb**

You can specify an events callback to listen to all passing commands. You will receive them before any tasks and will have a chance to override them.

When you're done working with the library, call sim_stop() so it exits correctly.

That's all.

## Paths

All paths can contain "**%APP%**" or any operating system environmental variables to be expanded to full path.

"**%APP%**" expands to the application folder, "**%USERPROFILE%**" to the user profile folder, etc.

# API Commands

All commands are inherited from the **sim_cmd** class:

```{ int error; char type[20]; }```

* **error** - an error code or 0 if the command was processed successfully
* **type** - the type of the command, i.e. "quit"

**All command class members must be 4-byte aligned!** In particular, we use 4-byte 'bool4' and 'char4' types.

## C++ details

In C++, all the command classes have a () operator so they could be called as functions, and there is a singleton **sim** of class SimAPI with all command classes as members.

So you can use: ```sim.quit();``` to send the quit message. This is not required, you can code it whichever way you like, it's just "syntax sugar".

The library supports multi-threading, but if you plan to send commands from multiple threads, you need to use a different SimAPI object for each thread or do something like: ```{ sim_quit cmd; cmd(); }``` because the **sim** singleton is not multi-threaded.

## Generic

### quit

```sim.quit([message]);```

Instructs the library to immediately stop working and release all resources.

Can be sent by the library in response to a fatal error, in which case the **message** member will contain the proper error description and the error code in **sim_cmd** will be set.

Host applications don't have to send this message, sim_stop() will do it for you.

### log

```sim.log([code,] message);```

By default is handled by the "supervisor" task, which writes the message to "**simcoin.log**". You can also print these messages or do any kind of processing in the events callback.

If you don't want messages to be written into the log file, handle the "log" event and do whatever logging you want.

| Type      | Name    | Description
|-----------|---------|-----------------------------------------------------
| char      | code    | Optional code for the message. Default is space. Typical are: '!' = attention, '+' = positive/success, '?' = unclear, '#' = debug (logged only in debug mode).
| char[255] | message |  Message text. Using new lines is strongly discouraged.