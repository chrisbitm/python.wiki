The `SET` command is used to manage Environment Variables in Windows. These Variables are useful for storing and manipulating Data during Script Execution. However, it is used as a one time instance.  This means that 

# Basic Syntax
```batch
SET [variable=[string]]
```

# Usage
## Create or Set a Variable
```batch
SET greeting=hello
```

## Display a Variable
```batch
ECHO %greeting%
``` 

## Prompt for User Input
```batch
SET /p greeting=How do you normally greet people:
```
### Output
![image](https://github.com/user-attachments/assets/0663c576-f6bc-411e-811d-4ec3fc2593bf)

Now, if you run the `ECHO` Command again.  Output is a `Yo!` because `greeting` is overwritten

## Manipulate Strings
Using `SET` with parameters like `/A` allows for basic arithmetic:
```batch
SET /A result=5+3
ECHO %result%
```
* This sets `result` to `8`.

## Conditional Variable Expansion
Use `SET` with string substitution:
```batch
SET text=Game, Start
SET text=%text:Start=End%
ECHO %text%
```
* This replaces `Start` with `End` in the String passed to `text` Environment Variable.
* In the Second Line, the `:` signifies what word to be replaced.  `CMD` finds the Verbatim Text in the String and replaces it with the Text after the `=`
