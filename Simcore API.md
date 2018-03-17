# Introduction

Simcore is a core Simcoin library, it's a base on top of which everything is built.

The goal is to combine here some basic functionality that requires absolute minimum of state, and to hide all or almost all system-dependent stuff here.

Unless explicitly stated otherwise, all core API functions return a negative integer error code or 0 on success.

# General

## core_time

```core_time();```

Returns the current time as an int64 number of microseconds since the year 2000 (to convert to the UNIX timestamp: divide by 1 million and add 946684800 to it).

## core_now

```core_now();```

This is a special function to measure tiny, relative time intervals, in particular with the 'msecs' class. It is not tied to the system time.

It returns an int64 number of microseconds. Uses QueryPerformanceCounter() internally.

## core_date

```core_date(date, utc);```

Returns the CORE_DATE structure: ```{ int year, month, day, hour, minute, second, msec; }```

**utc** can be 0 (local time) or 1 (universal coordinated time).

## core_sleep

```core_sleep(ms);```

Sleeps the requested number of milliseconds.

## core_cs

```core_cs(action, cs);```

Provides 4 actions for critical sections: "init", "enter", "leave" and "destroy".

Use it to limit access to something by only one thread at a time.

**cs** is an opaque object, 24 bytes in size.

## core_vmem

```core_vmem(action, ptr[, size[, reserve]]);```

This function allows you to manage virtual memory.

**action** can be:

* "**alloc**" - reserves **reserve** bytes and commits the first **size** bytes of it. If you reserve and commit the same amount - set **reserve** to 0. **ptr** is not used and should be set to NULL.
* "**commit**" - commits a section of the previously reserved block. **reserve** is not used.
* "**release**" - releases a section of the previously committed block. **reserve** is not used.
* "**free**" - frees the whole memory block. Only **ptr** is used.

**Returns**: **ptr** or NULL on error.

## core_utf

```core_utf(direction, a, w, dst_len);```

This function provides conversion to/from UTF-8.

* **direction** can be ">" (from UTF-8 chars to wide chars) or "<" (from wide chars to UTF-8 chars)
* **a** is the UTF-8 chars string
* **w** is the wide chars string
* **dst_len** is the size of the destination buffer (**in characters, not bytes!**)
 

## core_log

```core_log(path, code, message);```

Logs a message with an optional code. Default code is space. Typical other codes are: '!' = attention, '+' = positive/success, '?' = unclear, '#' = debug.

## core_randomize

```core_randomize([seed]);```

Seeds the random numbers generator with a 16-byte seed. If **seed** is NULL then the generator is seeded with cryptographic randomness from the system.

You do not have to call this function as the generator is automatically seeded.

## core_random

```core_random(dst, size, cryptographic);```

Generates **size** random bytes. If **cryptographic** is not 0 then the bytes are suitable for cryptographic operations (obtained from RtlCryptGenRandom() on Windows). Otherwise **xoroshiro128+** pseudo-RNG is used.

## core_crc

```core_crc(bits, data, size);```

Calculates CRC of various bit lengths. **bits** can be [1, 3, 4, 5, 6, 7, 8, 10, 12, 14, 16, 24, 32].

**Returns**: CRC or 0 if you mess up the parameters.

# File System

All the API functions that deal with files or folders support UTF-8 encoding.

## core_fs_expand

```core_fs_expand(path, out);```

Makes the path lowercase and copies it to **out**, which should be at least MAX_PATH (260 bytes) in size.

Expands **%APP%** into the program folder. Also expands any environmental variables enclosed in %%.

## core_fs_mkdir

```core_fs_mkdir(path);```

Creates all the missing folders in the path.

## core_fs_copy

```core_fs_copy(from, to, overwrite);```

Copies the file.

**overwrite** can be 0 (false) or 1 (true).

## core_fs_rename

```core_fs_rename(from, to, overwrite);```

Renames (or moves) the file.

**overwrite** can be 0 (false) or 1 (true).

## core_fs_remove

```core_fs_remove(path);```

Deletes the file. Doesn't work on folders.

## core_fs_find

```core_fs_find(wildcard, out, size);```

Finds a file or a folder matching the wildcard.

**Returns**: a handle to pass to core_fs_find_next(), as well as the name and size of the first found object. If **size** < 0 then this object is a folder.

## core_fs_find_next

```core_fs_find_next(handle, out, size);```

Finds the next file or folder matching the wildcard provided in core_fs_find().

**Returns**: 0 = no more results, 1 = found, as well as the name and size of the next found object. If **size** < 0 then this object is a folder.

## core_fs_time

```core_fs_time(path, created, modified);```

Returns creation and modification timestamps for the file in our [[Time Format]].

# INI Files

INI files are limited to 1 Mb in size with each line being 300 bytes or less.

Variable names are case-sensitive and must be shorter than 50 characters.

## core_ini_get

```core_ini_get(path, name, value, size);```

Gets a variable by its name from the file.

A variable can have multiple values:

```
name = value1
     = value2
     = value3
```     

in which case all values are combined with the new line ("\n") character.

## core_ini_set

```core_ini_set(path, name, value);```

Sets a variable in the file.

Multi-line variables are supported by using the "\n" character.

NULL value pointer deletes this variable from the file.

## core_ini_next

```core_ini_next(path, mask, out, size);```

This function allows enumerating INI records.

The mask follows the same rules as the file mask in DOS: '*' matches everything and '?' matches any single character.

Records are returned as "name=value" pairs, with no spaces around '='.

Multi-line values are returned separately for each line using the same root name.

It's OK to change the mask in the middle of enumeration (it will be applied from the current position on).

_NOTE: You should keep iterating until this function fails, otherwise enumeration will not be reset and some resources will not be freed._

This function is multi-threading safe because each thread allocates its own resources. But no more than 8 threads are allowed to enumerate at the same time.
