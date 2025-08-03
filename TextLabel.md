# Purpose

Mini Micro's TextDisplay is useful, but it doesn't lend itself to easy HUD setup. This is due to the fact that old text is not automatically erased when you write new text, unless you completely overwrite the old text. This can lead to some unexpected output. See [this article](https://dev.to/bibleclinger/textlabel-for-mini-micro-a0n) for more information (but please note that the article should not be taken as an authority on the API. Use the docs here for up-to-date API information.)

This class represents a text label that keeps track of what text was written and where it was written. This means the programmer can focus on updating the existing label instead of worrying about tracking old text.

# API Summary

Fields:
- `TextLabel.eJustificationType`

Functions:
- `TextLabel.Create`
- `TextLabel.Make`
- `TextLabel.print`
- `TextLabel.clear`
- `TextLabel.setColor`
- `TextLabel.setBackColor`
- `TextLabel.setDisplay`
- `TextLabel.setPrefix`
- `TextLabel.move`

# Property Documentation

## `TextLabel.eJustificationType`

- `TextLabel.eJustificationType.LEFT` is the default and aligns left, so `row` and `column` represent the first character printed. `prefix` is printed on the left. This is the default option.
- `TextLabel.eJustificationType.RIGHT` is the default and aligns right, so `row` and `column` represent the last character printed. `prefix` is printed on the right.
- `TextLabel.eJustificationType.CENTER` attempts to center the text around `row` and `column`. `prefix` is printed on the left.
- `TextLabel.eJustificationType.PREFIXCENTER` is the same as `TextLabel.eJustificationType.CENTER`, but provided for convenience.
- `TextLabel.eJustificationType.CENTERPREFIX` is similar to `TextLabel.eJustificationType.CENTER`, but `prefix` is printed on the right.

# Function Documentation

## TextLabel.Create(column, row=null)

This function actually can be thought of as having two overloaded forms. In the simple form, you may call the function with the following two parameters:

- `column`: a number representing which column of the TextDisplay this label should be positioned
- `row`: a number representing which row of the TextDisplay this label should be positioned

If either `column` and `row` are NOT numbers, then the function attempts to read `column` as a map of parameters for advanced TextLabel creation. `row` is ignored. If `column` is NOT a map, then this fails, and `null` is returned.

The following map parameters are accepted:

- `display`: the TextDisplay you wish the label to be applied to. Default value is `text`, which in a fresh Mini Micro boot without any modifications will point to the default TextDisplay.
- `column`: the column to write the label. Default: 0
- `row`: the row to write the label. Default: 0
- `eraseChar`: if a character needs to be erased, this character will be used. If you supply a string, only the first character will be used. This is useful if you have a TextDisplay where a space is not the default background value, perhaps in some ASCII-style art games. This can also be useful for debugging to make sure your labels are properly printing and erasing. Default: " " (ie. a space)
- `terminatorChar`: the character to write at the end of each print operation. If you supply a string, only the first character is used. **This is experimental.** If you find a practical use case for this, please let me know. Default: "" (ie. an empty string)
- `color`: The color to print the text. You can use standard Mini Micro color strings, including the color constants such as `color.blue`. Default: `null`. A null value means that the TextDisplay's `color` is used. *Note: For erasing, the TextDisplay's `color` setting is used.*
- `bgcolor`: The color to print the background of the text. You can use standard Mini Micro color strings, including the color constants such as `color.blue`. Default: `null`. A null value means that the TextDisplay's `backColor` is used. *Note: For erasing, the TextDisplay's `backColor` setting is used.*
- `maxLen`: The maximum length to print to the label, at which point the rest of the string will be truncated. Default: -1. Anything less than 1 carries a semantic meaning of no limit. This does not take the `prefix` into account.
- `prefix`: A string prefixed to the label. This is not guarded by the `maxLen` entry. Default: "" (ie. an empty string)
- `justification`: A `TextLabel.eJustificationType` value. This determines how text should be aligned based on the given row and column.

Example 1:

```miniscript
import "bclib"

scoreLabel = bclib.TextLabel.Create(5, 25) // Column and row
```

Example 2:

```miniscript
import "bclib"

healthLabel = bclib.TextLabel.Create({"column":50, "row":25, prefix:"Health: "}) // Advanced object creation method.
```

## TextLabel.Make(column, row=null)

Alias of TextLabel.Create

## TextLabel.print(text)

Prints `text` at the column and row of the label. If the length of `text` is less than what was printed last time, then `eraseChar` is used to pad the end of the string to erase the rest of the old message.

Input:

- `text`: If null, then clears the label, including the prefix. If an empty string, then clears the label, excluding the prefix. If a non-empty string, then it attempts to print `text`. Also, if `prefix` has been defined, then `prefix` is prepended to `text` before the print.

Example code:

```miniscript
import "bclib"

count = bclib.TextLabel.Create({"column":25, "row":15, "prefix":"Countdown: "})
clear
for i in range(10, 1)
    count.print i
    wait 1
end for
count.setPrefix
count.print "0!! Blast off!"
```

# TextLabel.clear(ignorePrefix=false)

Clears the label.

Input:

- `ignorePrefix`: If true, it only clears the text last printed, and ignores the label. If false, it clears both the prefix and the text last printed. Default: false

Note: Either effect can be achieved by calling `TextLabel.print`.

# TextLabel.setDisplay(self, display)

This changes the display that the label is bound to.

Input:
- `display`: The TextDisplay to which to bind this TextLabel.

Note: This forces a clear of the TextLabel.

# TextLabel.setColor(self, newColor)

This sets the color of the label.

Input:
`newColor`: A Mini Micro color string, such as "#FFFFFF" or `color.white`.

# TextLabel.setBackColor(self, newBackColor)

This sets the background color of the label.

Input:
`newColor`: A Mini Micro color string, such as "#FFFFFF" or `color.white`.

# TextLabel.setPrefix(self, prefix)

This changes the prefix of the label. The prefix is what is prepended to any text sent to `TextLabel.print`. 

Input:
- `prefix`: The string to write as the label prefix. If null, then an empty prefix is set. If a non-string, then it is converted to a string.

Note: This forces a clear of the TextLabel.

# TextLabel.move(self, column, row)

This moves the label to new coordinates on the currently-bound TextDisplay.

Input:
- `column`: a number representing the column at which to write the label
- `row`: a number representing the row at which to write the label

Note: invalid coordinates invoke undefined behavior.