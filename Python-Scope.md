[Under Construction]

***


Scope refers to the region of the code where a variable is recognized and can be accessed. There are four types of scope in Python.  This is known as the LEGB Rule (Local, Enclosing, Global and Built-in).

## Global Scope
Variables are defined at the top level of a Module, outside of all Functions. These are accessible from any part of the Code.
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
  * ` return greeting` returns the String when . 
* `greet = say_greet()`
  * The Function `say_greet()` is set the the Variable `greet` on the Global Scope.
* `print(greet)` outputs the String to Console.

## Local Scope
```python
greeting = "Hello!"

def say_greet():
    greeting = "Yo!"
    return greeting

greet = say_greet()

print(greet)
```
* `def say_greet()` Defines a function named say_greet.
  * `greeting` is reassigned and is set with the Value `"Yo!"`.
  * The Function returns the Local Variable `greeting` when called.
* `greet = say_greet()`
  * The Function `say_greet()` is set the the Variable `greet` on the Global Scope.
* `print(greet)` outputs the String to Console.





def outer_function():
    outer_variable = "I'm outside!"

    def inner_function():
        print("Hey!")
        return outer_variable

    return inner_function()

# Calling the outer function
foo = outer_function()

# Output I'm outside to Console
print(foo)


## En