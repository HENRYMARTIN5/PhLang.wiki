# Syntax
This page document the syntax of achieving several tasks in pHLang, including `if`, `for`, `while`, etc.

### If
```basic
if <Expression> then
    # Do some task
end
```

### Logic Flow
```basic
if <Expression> then
    # Do some task
elif <Expression> then
    # Do some task
else then
    # Do some task
end
```

### While
```basic
while <Expression> then
    # Do some task
end
```
### While - Method 2
```basic
for i = 0 to 5 then
    # Do some task
end
```

### Variables
```basic
var myvariable = "This is a variable!"
# Now, you can reference your variable later
```

### Lambda function
```basic
func ExclamationMarkIfy(something) -> something + "!"
```