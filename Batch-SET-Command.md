The `SET` command is used to manage Environment Variables in Windows. These Variables are useful for storing and manipulating Data during Script Execution. However, it is used as a one time instance.  This means that 

# Basic Syntax
```batch
SET [variable=[string]]
```

# Usage
## Create or Set a Variable
```batch
SET greeting=Game
```

# String Concatenation
```Batch
SET greeting=%greeting% is Over
```

## Display a Variable
```batch
ECHO %greeting%
``` 

## Prompt for User Input
```batch
SET /p greeting=How do you normally greet people:
```

## Manipulate Strings
Using `SET` with parameters like `/A` allows for basic arithmetic:
```batch
SET /A result=5+3
ECHO %result%
```

## Conditional Variable Expansion
Use `SET` with string substitution:
```batch
SET text=Game, Start
SET text=%text:Start=End%
ECHO %text%
```
* This replaces `Start` with `End` in the String passed to `text` Environment Variable.
* In the Second Line, the `:` signifies what word to be replaced.  The **Exact** Text is replaced the Text after the `=` sign

You cannot use the Environmental variable by itself in Console.  You will generate an error if you do.  The reason as to why this occurs because when you directly type `%greeting%` into the console, it evaluates the variable and substitutes its value `hello`. The Console then tries to execute `hello` as if it were a command or program, but since `hello` isn't a valid command or executable, it raises the error.

![image](https://github.com/user-attachments/assets/b5260965-9bee-4ad9-af2f-73570ed9f486)