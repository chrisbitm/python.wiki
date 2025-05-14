An if statement in Python is a control flow structure that lets you execute a block of code only if a specific condition is true. It's how Python makes decisions.

# Simple If Block

```Python
age = 18

if age >= 18:
    print("You are an adult.")
```
* The Code Block check if `age` is **Greater Than OR Equal** to `18`.  Since it is, Console will output `You are an adult`.


However, if you had a value that didn't evaluate a true condition.  A simple IF Block won't run.
```Python
age = 15

# Won't run if Age is less than 18
if age >= 18:
    print("You are an adult.")
```

# If-Else Statement 
An If-Else lets you execute a block of code if regardless if a condition is True or False.
```Python
age = 15

if age >= 18:
    print("You are an adult.")
else:
   print("You are a minor")
```

# If-Elif-Else
An If-Elif-Else lets you execute a block of code that Checks various Conditions.

```Python
age = 0

if age >= 18:
    print("You are an adult.")
elif:
   print("You are a minor")
else:
   print("You aren't even born yet.")
```