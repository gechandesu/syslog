# Write Messages into System Journal

`syslog` module is a thin wrapper around syslog C API. Read the
[syslog(3)](https://www.man7.org/linux/man-pages/man3/syslog.3.html)
manual page for details.

Basic usage:

```v
import syslog

mut log := syslog.open()
defer {
	log.close()
}

log.send(.info, 'Hello, World!')
```
