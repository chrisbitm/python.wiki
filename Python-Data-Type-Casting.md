Type casting in Python is the process of converting one data type into another. It can be done either implicitly or explicitly.

## Implicit Casting
Python doesn't need to be declared.  It knows what Data Type to assign based on the Criteria. 
```python
x = 10
y = 3.5   
z = x + y 
```

## Explicit Casting

### Converting a Value to an `int()`
```python
a = "10"
b = int(a)
```

### Converting a Value to a `float()`
```python
a = "10.5"
b = float(a)
```

### Converts a Value to a `str()`
```Python
a = 10
b = str(a)
```
### Converting a Value to a `list()`.
```Python
a = "hello"
b = list(a)
```
* `b` will be of `list` Data Type and contain each letter as an Index

### Converting a Value to a `tuple()`
```python
a = [1, 2, 3]
b = tuple(a)
```

### Converting a Value to a `set()`
```Python
a = [1, 2, 2, 3, 3]
b = set(a)
```

### Converting a Sequence of key-value pairs to a `dict()`ionary.
```python
a = [("name", "Alice"), ("age", 30)]
b = dict(a)
```

The ability to cast one Data Type has its uses as it helps ensure the correct operations and manipulations are performed.

## Getting the Class (Type) of Data
The `type()` Function is used to determine the Objects' Class.   When you pass an Object as an Argument to `type()`, it returns the Class Type of that Object.
```Python
print(type(42))            # <class 'int'>
print(type(3.14))          # <class 'float'>
print(type("Hello"))       # <class 'str'>
print(type([1, 2, 3]))     # <class 'list'>
print(type((1, 2, 3)))     # <class 'tuple'>
print(type({'a': 1}))      # <class 'dict'>
```
```Python
n = 42
print(type(n))


print(type(3.14))          # <class 'float'>
print(type("Hello"))       # <class 'str'>
print(type([1, 2, 3]))     # <class 'list'>
print(type((1, 2, 3)))     # <class 'tuple'>
print(type({'a': 1}))      # <class 'dict'>
```