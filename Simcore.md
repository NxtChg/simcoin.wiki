# Introduction

Simcore is a core Simcoin library, it's a base on top of which everything is built.

The goal is to combine here some basic functionality that requires absolute minimum of state, and to hide all or almost all system-dependent stuff here.

Unless explicitly stated otherwise, all core API functions return a negative integer error code or 0 on success.

# General

## core_time

```core_time();```

Returns the current time as an int64 number of microseconds since the year 2000 (to convert to the UNIX timestamp: divide by 1 million and add 946684800 to it).
