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
* `b` is 10.0

### Converts a Value to a String
```Python
a = 10
b = str(a)
```
* `b` is "10".  Despite being a Number, its Type is now a String

### Converting to a List.
Converting Values to a List have two different behaviors.  Take note of the Parathesis vs Brackets in the following examples.
```Python
# Converting a String

a = "hello"
b = list(a)
```
* `b` will output ['h', 'e', 'l', 'l', 'o'].

# Converting an Integer

c = 3
d = list[c]
```
* Notice the chang e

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