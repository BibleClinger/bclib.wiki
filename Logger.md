This class is to be used for logging, such as logging errors, information, or debug information.

# API Documentation

Properties:

- Logger.eLevels: Enum

Functions:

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

# Property Documentation

## Logger.eLevels: Enum
- TRACE
- DEBUG
- INFO
- WARNING
- ERROR
- FATAL

These represent the different levels of severity of significance of the log.

# Function Documentation

## Logger.Create(destination)

Creates an instance of Logger.

Input:
- `destination`: This is where the Logger instance will attempt to send all logged data. This can be the following types:
 - `string`: Logger attempts to open a file with `destination` as the path and `writeMode` as the read-write mode. If the file already exists, it will be destroyed, and opened for writing.
 - `TextDisplay`: This will log to the TextDisplay with TextDisplay.print
 - `null`: This will log to memory.
- `writeMode`: If `destination` is a string, then this is interpreted as the read-write mode to open the file. Accepted modes are "r+", "w", "w+", "a", and "a+". If a valid `FileHandle` fails to return from `file.open`, then this function returns null.

Return:
- A valid Logger instance, or null if `destination` is not one of the accepted types or if `destination` is a string but the file fails to open.

## Logger.Make

Alias for Logger.Create

## Logger.filter

## Logger.filterIn

## Logger.filterOut

## Logger.log

## Logger.trace

## Logger.debug

## Logger.info

## Logger.warn

## Logger.error

## Logger.fatal

## Logger.format

## Logger.flush

## Logger.deinit