Type casting in Python is the process of converting one data type into another. It can be done either implicitly or explicitly.

### Implicit Casting
Python automatically converts a variable from one type to another.
```python
x = 10    #<-- x: 10 is Int
y = 3.5   #<-- y: 3.5 is Float
z = x + y #<-- z: 13.5 is Float
```

### Explicitly Casting
You can also manually convert a Variable from one Data Type to another using predefined built-in Functions.

```Python
# Integer to float
x = 5
y = float(x)  # y will be 5.0

# Float to integer
a = 7.2
b = int(a)  # b will be 7

# Integer to string
c = 10
d = str(c)  # d will be '10'

# String to integer
e = '20'
f = int(e)  # f will be 20

```
* This ability to cast one Data Type has its uses as it helps ensure the correct operations and manipulations are performed.