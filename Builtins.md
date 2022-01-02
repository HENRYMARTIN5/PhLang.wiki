The following is a list of builtin functions and objects:
 - `Null` - Represents the Python object `None`, returns false in an if statement and is present when a variable is empty
 - `false` - Boolean for `false`
 - `true` - Boolean for `true`
 - `math_pi` - Represents an approximation of Pi in the form of a float
 - `print(<String>)` - Prints a `String` to the console
 - `print_ret(<String>)` - Prints a `String` to the console using a return value **[Testing function, deprecated]**
 - `input()` - Waits for a string to be written to the console and the enter key pressed
 - `input_int()` - Same as input, converts input to int afterwards
 - `clear()` - Clears the console
 - `cls()` - Shortened version of `clear()`
 - `is_num(<Any>)` - Checks if a given object is of type `Float` or `Int`
 - `is_str(<Any>)` - Checks if a given object is of type `String`
 - `is_list(<Any>)` - Checks if a given object is of type `List`
 - `is_func(<Any>)` - Checks if a given object is of type `Function`
 - `append(<List>, <Any>)` - Appends a given object to a given list, preferably a variable containing a list
 - `pop(<List>)` - Pops off the first value of a given list, preferably a variable containing a list
 - `extend(<List>, <List>)` - Joins the second list at the end of the first, preferably a variable containing a list
 - `len(<List or String>)` - Returns the number of characters in a `String`, or the number of elements in a list
 - `run(<String)` - Evaluates the contents of the given filename
 - `python(<String>)` - Evaluates Python code
 - `py(<String>)` - Shortened version of `python(<String>)`
 - `py_import(<String>)` - Imports a python module for usage in `python(<String>)`
 - `readfile(<String>)` - Reads a given filename and returns the text.
 - `math_<function>(<Params>)` - Performs the corresponding math function using the `math` module in python. (Lots of builtins were defined under this naming scheme, and as such I cannot document them here. If you would like to see them, check the source code.)
 - `import(<String>)` - Runs the code contained in a package, found in your install directory, underneath the `packages` folder. New packages can be installed using `phlang install <package name>`
 - `delay(<Number>)` - Delays the given number of seconds before returning `Number.Null`
### THIS WIKI PAGE IS INCOMPLETE!
To find a full list of all the builtins, check line `2635` for all builtins.