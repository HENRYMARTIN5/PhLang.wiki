# Contributing to pHLang

This document contains a brief summary of how pHLang works, and how to contribute your own features and functions in a simple way.

This document contains multiple guides, the following is a list:

* [Adding a builtin function](https://github.com/HENRYMARTIN5/PhLang/wiki/Contributing#adding-a-builtin-function)

# Adding a builtin function
 To add a builtin function, follow the development environment guide and setup your environment. Go to `core.py` and scroll to line [2577](https://github.com/HENRYMARTIN5/PhLang/blob/master/phlang/phlang.py#L2577). Go to the bottom of the `global_symbol_table.set()` calls and add your own. In this tutorial, I'll be giving instructions on setting up the function `greet(name)`.

For my tutorial function, my global symbol table statement might look like this:
```py
global_symbol_table.set("greet", BuiltInFunction.greet)
```

Great! We're one third of the way done!

Now, scroll to line [2226](https://github.com/HENRYMARTIN5/PhLang/blob/master/phlang/phlang.py#L2226). At the bottom of the assignment statements there, add your own. For my tutorial function, it might look something like this:
```py
BuiltInFunction.greet = BuiltInFunction("greet")
```

Two thirds done! 

Now, scroll to line [1757](https://github.com/HENRYMARTIN5/PhLang/blob/master/phlang/phlang.py#L1757). Add a method in the class that corresponds to your function name you defined, prefixed with `execute_`. Now, add two parameters, `self` and `exec_ctx`. Now, you can execute anything you want in that function. Now, go immediately below the function and add a line stating:

 `execute_<your function name>.arg_names = []`

If you want to add parameters, add a string to the array `arg_names`. In my case, my parameter will be called `name`. To return a value, call `return RTResult().success(<Value, can be String(str) or Number(int or float)>)` To fetch parameters, use `exec_ctx.symbol_table.get('<parameter name>')`. Continuing my `greet(name)` example, here is what that might look like:

```py
def execute_greet(self, exec_ctx):
  print("Hello, " + str(exec_ctx.symbol_table.get('name')) + "!")
  return RTResult().success(Number.null)
execute_print.arg_names = ['name']
```

Done! If you have any questions about how pHLang works, make an issue.