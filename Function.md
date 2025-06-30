# Purpose

Miscellaneous functions that don't quite have a home -- at least not yet.

# API Summary

- `parseMapArgs(mapArgs, search, default=null, remove=false)`

# Detailed Documentation

## parseMapArgs(mapArgs, search, default=null, remove=false)

This function looks inside `mapArgs` for the key `search`. If it finds it, it returns the value; if it doesn't, it returns `default`. If it finds it, and if `remove` is true, then it removes `search` from `mapArgs`.

Input:
- `mapArgs`: The map to search.
- `search`: The key to search in the map.
- `default`: If the key can't be found, this is returned. Default: `null`
- `remove`: If true, and if the key is found in the map, then the key is removed from the map. Default: `false`

This function can be used to parse maps that are used as variadic function parameters. See [this article](https://dev.to/bibleclinger/does-miniscript-need-variadic-functions-53a0) for more information.