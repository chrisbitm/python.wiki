In Windows Batch Scripting, the `@` symbol is used to control Command Echoing.  By default, Batch Commands are displayed in the Command Prompt before execution.  When you prefix a command with `@`, it prevents that particular command from being Echoed.

```batch
@echo off
echo Hello, World!
```
- `@echo off` ensures no commands are echoed.
- `echo Hello, World!` displays "Hello, World!" without showing either Command nor String in the Terminal Window.
