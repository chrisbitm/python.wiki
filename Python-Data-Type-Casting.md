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
b = dict(a)  # b will be {'name': 'Alice', 'age': 30} (dict)
```

The ability to cast one Data Type has its uses as it helps ensure the correct operations and manipulations are performed.