This class is to be used for logging, such as logging errors, information, or debug information.

# API Documentation

- Logger.Create
- Logger.Make
- Logger.filter
- Logger.filterIn
- Logger.filterOut
- Logger.log
- Logger.trace
- Logger.debug
- Logger.info
- Logger.warn
- Logger.error
- Logger.fatal
- Logger.format
- Logger.flush
- Logger.deinit

# Detailed Documentation

## Logger.Create(destination)

Creates an instance of Logger.

Input:
`destination`: This is where the Logger instance will attempt to send all logged data. This can be the following types:
 - `string`: Logger attempts to open a file with `destination` as the path and "w" as the permissions. If the file already exists, it will be destroyed, and opened for writing.
- `TextDisplay`: This will log to the TextDisplay with TextDisplay.print
- `null`: This will log to memory.

## Logger.Make

Alias for Logger.Create

Logger.filter
Logger.filterIn
Logger.filterOut
Logger.log
Logger.trace
Logger.debug
Logger.info
Logger.warn
Logger.error
Logger.fatal
Logger.format
Logger.flush
Logger.deinit