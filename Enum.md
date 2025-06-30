# API

- [Enum.Create(names, numericals=null)](#Enum.Create(names,-numericals=null)
- [text](url)
- Enum.Make(names, numericals=null)
- Enum.names(self, readOnly=false)
- Enum.ids(self, readOnly=false)
- Enum.count(self)
- Enum.getName(self, id)

## [Enum.Create(names, numericals=null)]

This function is called to create an Enum type.

Input:

- `names`: It can be either a white-space-separated string, or else a list of strings.
- `numericals`: Optional parameter. Do not use unless you want to supply your own specific numerical representation for each string. This is probably best used for specific circumstances where you're trying to create a corresponding Enum type to one on another system. `numericals` must be a list of numbers with a length equal to the amount of entries collected from `names`.

To create an enum for a traffic light representing green, yellow, and red, the following code could be used:

```miniscript
import "bclib"

trafficEnum = bclib.Enum.Create("GREEN YELLOW RED")
```

## Enum.Make(names, numericals=null)

Alias for Enum.Create

Enum.names(self, readOnly=false)
- Enum.ids(self, readOnly=false)
- Enum.count(self)
- Enum.getName(self, id)
