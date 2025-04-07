The `ECHO` Command is used to display messages, turning command-echoing on or off, and writing Text to files.

# Syntax
```
ECHO [ON | OFF]
ECHO [message]
``` 
# Usage
## Turning Off `ECHO` Command
The Command-Line Interpreter displays whatever commands passed by default before being executed.  There is a way to alleviate this.
```batch
ECHO OFF
```
* `ECHO OFF` ensures no commands are echoed.  This also means that the Current Directory no longer shows despite how many times the **Enter** Key is pressed.  You can still run Commands though.

## Displaying a Message
`ECHO` will display messages as Strings.  The use of Quotes is not needed, unless you want the message to display them as well. Integers, Floats and Fractions will also be interpreted as such.
```batch
ECHO Game is Over!
```
```batch
ECHO 12345
```
```batch
ECHO 25.5!
```
```batch
ECHO 3 3/4!
```

## Creating Blank Lines
To output a blank line, use:
```batch
echo.
```
* This will only create one at a time.  If a Second Period Character is added, then that will be the only Character on what was supposed to be a blank line.
* If a file named `echo` exists in the working directory, the Interpreter (cmd.exe) may mistakenly interpret it as referring to that file instead of recognizing `echo` as the Command. This happens because, in Windows, command resolution can sometimes prioritize certain files in the current directory over built-in commands, creating ambiguity. 

You can either ensure there's no file named `echo` in the working directory or use this method for generating blank lines.
```batch
echo(
```
* This works because the parentheses prevent ambiguity with any file named `echo`.
* This can be used as the "de facto" method for blank lines just to be on the Safe side.

In Batch Scripting, the Command `ECHO OFF` will just be interpreted 