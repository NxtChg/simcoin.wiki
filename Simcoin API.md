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
| char      | **code**    | Optional code for the message. Default is space. Typical are: '!' = attention, '+' = positive/success, '?' = unclear, '#' = debug (logged only in debug mode).
| char[255] | **message** |  Message text. Using new lines is strongly discouraged.


### cfg

```sim.cfg(action, name, value);```

Gets, sets or deletes a persistent configuration variable. Also allows to enumerate all available variables.

| Type      | Name   | Dir  | Description
|-----------|--------|------|-------------------------------------------------
| char[10]  | **action** | in     | Action to be performed. Can be: "get", "set", "enum" or "delete".
| char[50]  | **name**   | in/out | Name of the configuration variable.
| char[300] | **value**  | in/out | Value of the variable. Set it to the default value before calling.

If such variable is not found, it will be created with the value provided, otherwise its value will be returned.

By default all variables are stored in the "**simcoin.ini**" file (see [[Configuration]]).

You can handle this command to provide your own storage.

When enumerating, the results are returned *per calling thread* and are reset once you reach the end of enumeration, so ***it's important*** to send this command repeatedly until an error is returned. Otherwise the enumeration will not be reset and some resources will not be freed.

For enumeration, only the **name** matters and it can be a mask, similar to the Windows file mask: '*' matches everything and '?' matches any single character.

### cfg loaded

This event is sent when configuration file is loaded for the first time or reloaded after modification.

Code that caches configuration settings should listen to this event and update its settings.

### start task

```sim.start_task(name[, args]);```

Orders the supervisor to start a task. You can override this event to block any task.

| Type      |  Name    | Dir  | Description
|-----------|----------|------|----------------------------------
| char[20]  | **name** | in   | Name of the task.
| char[128] | **args** | in   | Task arguments.
| int       | **id**   | out  | Task ID.

## Ledger

### height

```sim.height();```

Returns the current ledger height.

### account

```sim.account(id);```

Returns the account from the ledger.

| Type      |  Name   | Dir  | Description
|-----------|---------|------|----------------------------------
| int64	    | id      | in   | Account ID.
| fsAccount | data    | out  | Account object of max possible size (see [[Block]]).

## Internal

The commands documented below are not intended to be used by hosts.

You shouldn't send them, because you will most definitely break something as they rely on internal structure of modules.
