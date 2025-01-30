In Python, the `print` statement is used to output Data to the Console. It can display Text, Numbers, among other Data Types.

```Python
# Game Over Message
print("Game Over")
```

```Python
print(3+5) # <-- Output: 8
```
You can even use a `print` Statement to display text with a Variable

```Python
# Variables
name = "Alice"
age = 12


# Statements / Output
print("My name is", name, "and I am", age, "years old")
```

## Getting the Data-Type
The `type()` Function is used to determine the Objects' Type. When you pass an Object as an Argument to `type()`, it returns the Class Type of that Object.
```Python
print(type(42))            # <class 'int'>
print(type(3.14))          # <class 'float'>
print(type("Hello"))       # <class 'str'>
print(type([1, 2, 3]))     # <class 'list'>
print(type((1, 2, 3)))     # <class 'tuple'>
print(type({'a': 1}))      # <class 'dict'>
```