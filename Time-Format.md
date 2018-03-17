# Time Format

For all its timestamps Simcoin uses the number of seconds since the first second of year 2000.

You can obtain this value as ```(Unix timestamp - 946684800)```.

A 32-bit signed integer allows to store time up to the year 2068. Unsigned integers - up to 2136.

To calculate the day of a particular timestamp, use: ```day = floor(time / (3600 * 24))```.


