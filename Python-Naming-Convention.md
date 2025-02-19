Below are Naming Conventions with detailed explanations followed by examples of each:

## Variable and Function Names
Use Lowercase Letters with Words separated by Underscores.  This is called Snake Case.
```python
def pay_bill():
    check_amount = 25.32
    tip = 0.15
    total_price = check_amount * tip
    return total_price
```

## Class Names
Capitalize the First Letter of each Word without Underscores.
```python
class BeautifulMorning:
    def shout_out():
        return "It's a Beautiful Morning"
```

## Constants
All Uppercase Letters with Words separated by Underscores.
```python
PI = 3.14159
MAX_CONNECTIONS = 100
DEFAULT_TIMEOUT = 30
```
* Constants are Variables whose Values are not intended to change once they have been set. They are used to define values that remain the same throughout the execution of a Program.

## Modules and Packages
Use short, lowercase names. Underscores can also be used.
```python
import my_module
from this_package import that_module
```

## Private Variables and Methods:
```Python
class MyClass:
    def __init__(self, name):
        self._name = name  # Private variable

    def _private_method(self):
        print("This is a private method")
```

## Special Methods:

Use double underscores before and after the name (also known as "dunder" methods).
```Python
class Person:
    def __init__(self, name, age):
        self.name = name  # Instance attribute
        self.age = age    # Instance attribute
    
    def __str__(self):
        return f"Person(Name: {self.name}, Age: {self.age})"
```