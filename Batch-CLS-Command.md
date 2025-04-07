# Overview
The `CLS` command in Windows Batch is used to clear the command prompt screen, removing any previous output and providing a clean slate for subsequent commands.

# Syntax
The Syntax is as follows
```
Clears the Screen

CLS
```
* There are no additional parameters or arguments for this Command.

# Usage
The `CLS` command is often used in Batch Scripts where repeated Output might clutter the Shell Window.  It can also be used for Single Sessions as well.

```batch
@echo off
echo Preparing environment...
timeout 2
CLS
echo Environment ready!
```
* In this script, the screen is cleared after a short delay to give the user a cleaner view of the next output.

# Common Applications
- **Improving readability**: Clears previous command outputs to provide a fresh display.
- **Organizing scripts**: Helps maintain a structured console output, particularly in interactive batch scripts.
- **User prompts**: When creating a menu-based system, clearing the screen enhances navigation.