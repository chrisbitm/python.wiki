Even if you do not have an If Condition that will always have a Clause that evaluates to True.  It is best practice to add an Else Clause anyways, despite that it will never be executed.

```Python
choice = None

while choice != 0:
    choice = input("State your Choice:  ")
    if choice == "1":
        print(1)
    if choice == "2":
        print(2)
    if choice == "3":
        print(3)
    if choice == "0":
        print("Exiting Loop")
        break;
```