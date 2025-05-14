Type casting in Python is the process of converting one data type into another. It can be done either implicitly or explicitly.

## Implicit Casting
In Python, a Value doesn't need to be declared; it knows what Data Type to assign based on the Criteria. 
```python
x = 10
y = 3.5   
z = x + y 
```

## Explicit Casting
### Converting to a Float
```python
a = 10
b = float(a)
```

### Converts to a String
```Python
a = 10
b = str(a)
```

### Converting to a List.
```Python
a = "hello"
b = list(a)
```

### Converting to a `tuple()`
```python
a = [1, 2, 3]
b = tuple(a)
```

### Converting to a `set()`
```Python
a = [1, 2, 2, 3, 3]
b = set(a)
```

### Converting a Sequence of key-value pairs to a Dictionary.
```python
a = [("name", "Alice"), ("age", 30)]
b = dict(a)
```

The ability to cast one Data Type has its uses as it helps ensure the correct operations and manipulations are performed.