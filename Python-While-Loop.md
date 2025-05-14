A while loop in Python repeatedly executes a block of code as long as a given condition is True.

```Python
count = 0
while count < 5:
    print("Count is:", count)
    count += 1
```
* `count` is `0`.
* `count += 1` means that the count will increase by 1 every time that the loop is executed.  This will eventually satisfy the expression `count < 5`.
* Count will display `0-4` in Console.

An infinite loop is a loop that never ends because its condition always evaluates to True. While this can be intentional (e.g., for servers or real-time systems), it's often a mistake.

```Python
count = 0
while count < 5:
    print("Count is:", count)
```
* The Variable `count` is never incremented, thus results in the loop running forever. 
* You need to hit `Ctrl` `C` on your Keyboard or exit out of the Script in order to interrupt an infinite loop.

## Break Statement
You can also intentionally run a loop indefinitely and use the `break` statement to exit out of it if a Condition is explicitly met.
```Python
while True:
    user_input = input("Enter 'exit' to quit: ")
    if user_input == 'exit':
        break
```
* Console will ask for user input indefinitely unless the Case-Sensitive Word `exit` is typed into the Console.

## Continue Statement
You can use the Continue Statement to force execution to the next iteration.  Be careful though, because everything else is skipped.
```Python
i = 1
while True:
    if i == 3:
        continue
    if i == 6:
        break
    print(i)
    i += 1
else:
    print("Out of the Loop")
```