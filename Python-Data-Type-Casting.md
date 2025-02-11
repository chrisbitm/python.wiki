Type casting in Python is the process of converting one data type into another. It can be done either implicitly or explicitly.

## Implicit Casting
Python doesn't need to be declared.  It knows what Data Type to assign based on the Criteria. 
```python
x = 10
y = 3.5   
z = x + y 
```

## Explicitly Casting
You can also either declare a specific Data Type or manually convert a Variable from one Data Type to another using predefined built-in Functions.
```Python
x = float(10)
y = str(3)
z = int(3.5)
```
* Keep in mind that if you declare `z = int(3.5)` you will get a `3` as Output since the Number `3` is an Integer and not a Floating Number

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