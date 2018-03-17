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