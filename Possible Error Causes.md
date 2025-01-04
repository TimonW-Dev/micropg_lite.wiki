The error handling has been reduced to a minimum in micropg_lite. This saves a lot of RAM consumption. However, the consequence of this is that some error messages are no longer as detailed.

In micropg_lite, the standard error messages from MicroPython are returned in most cases. This means that an error message can sometimes have several different causes.

This article lists all known error messages and the possible causes.

If you discover a new error message or another cause, we would be happy if you would let us know via an [issue](https://github.com/TimonW-Dev/micropg_lite/issues) or to the e-mail linked in [my profile](https://github.com/TimonW-Dev) to expand this article here.

## 08003:Lost connection
- The wrong database was specified in the connection.
- There is already a value in the table which has the same ID as the entry to be inserted.

## EHOSTUNREACH
- The device does not have an active WLAN connection.