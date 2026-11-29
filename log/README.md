# stdlib/log

Structured logging for Clay with level filtering and timestamps.

## Usage

```clay
import("stdlib/log")
```

## Logging

```clay
Log info("server started")
Log warn("disk space low")
Log error("connection failed")
Log debug("processing request")
```

Output:

```
2026-02-26T06:20:00Z [INFO] server started
2026-02-26T06:20:00Z [WARN] disk space low
2026-02-26T06:20:00Z [ERROR] connection failed
2026-02-26T06:20:00Z [DEBUG] processing request
```

## Configuration

```clay
// Set minimum level (messages below this level are suppressed)
Log level("warn")
Log debug("hidden")    // suppressed
Log info("hidden")     // suppressed
Log warn("shown")      // printed
Log error("shown")     // printed

// Add a prefix
Log prefix("[app]")
Log info("ready")      // [app] [INFO] ready
```

## Sending lines elsewhere

`output` takes a block that receives every line that passes the level filter, so logs can go
to a file, a socket or anywhere else. The block gets the level (`"debug"`, `"info"`, `"warn"` or
`"error"`), the message and the prefix; a block that declares fewer parameters is fine.

```clay
lines = []
Log output({ |level, msg, prefix| lines append(level + ": " + msg) })
Log info("hello")      // lines is now ["info: hello"]; nothing is printed
Log output(nil)        // back to the console
```

The sink replaces console output; print inside the block if you want both. If the block raises,
the error reaches the code that called `Log`.

## Methods

| Method | Description |
|--------|-------------|
| `debug(msg)` | Log at DEBUG level |
| `info(msg)` | Log at INFO level |
| `warn(msg)` | Log at WARN level |
| `error(msg)` | Log at ERROR level |
| `level(name)` | Set minimum level: `"debug"`, `"info"`, `"warn"`, `"error"` |
| `prefix(str)` | Set prefix for all messages |
| `output(block)` | Send each line to `block(level, message, prefix)` instead of the console; `output(nil)` restores the console |

Level priority: `debug` < `info` < `warn` < `error`. The API is chainable.
