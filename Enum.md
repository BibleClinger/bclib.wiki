# Purpose

This supplies the need for Enum types in Mini Micro. Instead of using "magic numbers" or strings, you can easily set up a type with readable names that correspond to numerical ids. This type also comes with a slightly extra layer of type safety (as much as you can expect in a scripting language).

See [this article](https://dev.to/bibleclinger/a-miniscript-enum-class-4pei) for a practical example of their use and a more detailed explanation.

In short, if you find yourself using a number variable to represent one state out of a finite set of states, you may simply need an Enum type.

# API Summary

- `Enum.Create(names, numericals=null)`
- `Enum.Make(names, numericals=null)`
- `Enum.names(self, readOnly=false)`
- `Enum.ids(self, readOnly=false)`
- `Enum.count(self)`
- `Enum.getName(self, id)`

# Detailed Documentation

## Enum.Create(names, numericals=null)

This function is called to create an Enum type.

Input:

- `names`: It can be either a white-space-separated string, or else a list of strings. In order to avoid naming clashes, your name selection should NOT begin with an underscore, nor should it match the names of any of the functions that belong to the Enum class, such as `names`, `ids`, `count`, or `getName`.
- `numericals`: Optional parameter. Do not use unless you want to supply your own specific numerical representation for each string. This is probably best used for specific circumstances where you're trying to create a corresponding Enum type to one on another system. `numericals` must be a list of numbers with a length equal to the amount of entries collected from `names`.

To create an enum for a traffic light representing green, yellow, and red, the following code could be used:

```miniscript
import "bclib"

trafficEnum = bclib.Enum.Create("GREEN YELLOW RED")
```

`trafficEnum` is now a map with three string entries (ie. "GREEN", "YELLOW", and "RED") with each one corresponding to a unique numerical id.

Note: The names and ids associated with an Enum type cannot be changed safely after type creation.

## Enum.Make(names, numericals=null)

Alias for Enum.Create

## Enum.names(self, readOnly=false)

Returns a list of names.

Input:

- `readOnly`: If true, returns the internal list of names. Modifying this list results in undefined behavior. By default, it is false, and a copy of the list is returned. This copy is safe for editing. This variable should only be set to true to save on performance by avoiding an explicit copy, but then care must be taken NOT to modify this list.

Example code:

```miniscript
import "bclib"

trafficEnum = bclib.Enum.Create("GREEN YELLOW RED")

print trafficEnum.names
```

Example output:

```
["GREEN", "YELLOW", "RED"]
```

## Enum.ids(self, readOnly=false)

Returns a list of the numerical ids that represent the underlying enum values.

Input:

- `readOnly`: If true, returns the internal list of ids. Modifying this list results in undefined behavior. By default, it is false, and a copy of the list is returned. This copy is safe for editing. This variable should only be set to true to safe on performance by avoiding an explicit copy, but then care must be taken NOT to modify this list.

Example code:

```miniscript
import "bclib"

trafficEnum = bclib.Enum.Create("GREEN YELLOW RED")

print trafficEnum.ids
```

Example output:

```
[0, 1, 2]
```

## Enum.count(self)

Returns the number of names associated with this Enum. This is also the number of ids associated with this Enum.

## Enum.getName(self, id)

Returns the name corresponding to this Enum's id.

Input:

- `id`: The id associated with this Enum to which you wish to retrieve its name.

Example code:

```miniscript
import "bclib"

trafficEnum = bclib.Enum.Create("GREEN YELLOW RED")

print trafficEnum.getName(trafficEnum.GREEN)
```

Example output:

```
GREEN
```

This is useful if you wish to log a recorded Enum value by name instead of by id.