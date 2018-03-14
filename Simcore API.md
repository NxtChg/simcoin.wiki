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

