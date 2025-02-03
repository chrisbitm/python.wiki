Scope refers to the region of the code where a variable is recognized and can be accessed. There are four types of scope in Python.  This is known as the LEGB Rule (Local, Enclosing, Global and Built-in).

## Global Scope
Variables are defined at the top level of a Script or Module, outside of all Functions. These are accessible from any part of the Code.
```python
# Hello! is the Greeting.
greeting = "Hello!"

# Function that returns greeting
def say_greet():
    return greeting

# Assigning greeting function to a Variable
greet = say_greet()

# Output Hello! to Console
print(greet)
```

## Local Scope
In the above example, "Hello" was the Greeting.  But, if you declared the same Variable inside of a Function, it becomes "localized" to that Function.
```python
# Hello! is the Greeting in Global Scope
greeting = "Hello!"

# Function that returns greeting
def say_greet():
    # Yo! is the greeting in say_greet Funtion
    greeting = "Yo!"
    return greeting

# Assigning greeting function to a Variable
greet = say_greet()

# Output Yo! to Console
print(greet)
```
# Enclosing Scope