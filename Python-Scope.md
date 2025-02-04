[Under Construction]
***
***
***

Scope refers to the region of the code where a variable is recognized and can be accessed. There are four types of scope in Python.  This is known as the LEGB Rule (Local, Enclosing, Global and Built-in).

## Global Scope
Variables are defined at the top level of a Module, (Or outside of all Functions / Classes).
```python
greeting = "Hello!"

def say_greet():
    return greeting

# Assigning greeting function to a Variable
greet = say_greet()

# Output Hello! to Console
print(greet)
```
* `greeting = "Hello!"` initializes a Global Variable called `greeting` with the Value `"Hello!"`.
* `def say_greet()` defines the function named `say_greet`.
  * ` return greeting` returns the Value. 
* `greet = say_greet()` initializes a Global Variable `greet` and Calls the Function `say_greet()`
* `print(greet)` outputs the Value to Console.

## Local Scope
```python
greeting = "Hello!"

def say_greet():
    greeting = "Yo!"
    return greeting

greet = say_greet()

print(greet)
```
* The Variable `greeting` is reassigned and is set with the Value `"Yo!"` inside Function `say_greet`.
* The Function `say_greet()` is set to the Variable `greet` on the Global Scope.
* `print(greet)` outputs the String to Console.

## Enclosing Scope (AKA Closure)
```Python
def outer_function():
    outer_variable = "I'm outside!"

    def inner_function():
        print("Hey!")
        return outer_variable

    return inner_function()

foo = outer_function()

# Output I'm outside to Console
print(foo)
```

* The Value "I'm outside!" is assigned to `outer_variable` inside the `outer_function()`.
  * The Nested Function called `inner_function()` is defined within `outer_function()`.
  * A string is declared using a `print() Statement 
  * `outer_variable` is Returned when called.
* `foo` initializes `outer_function()` and invokes `inner_function()` returning its result.
* `foo` is printed to the Console.

## Built-in Scope
Built-in Scope refers to the Scope that contains all of the built-in Functions, Exceptions, and Objects that are available by default.  These are the Objects provided automatically without needing to import them or define. The built-in Scope is always accessible and has the highest precedence in the scope lookup chain.

1. Built-In Functions such as `print()`, `len()`, `min()`, `max()`, and `abs()`, as well as many others.

2. Built-In Exceptions such as `ValueError`, `TypeError`, `IndexError`, etc.

3. Built-In Data Types such as `int`, `str`, `list`, `tuple`, `dict`, `set`, etc., which can be used without importing anything.

***

If a name exists in all Four of these Scopes, Python will first use the Value found in the Local Scope. If it’s not found there, it will continue searching in the Enclosing Scope, then the Global Scope, and finally the Built-In Scope.

