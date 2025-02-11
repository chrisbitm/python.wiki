You can assign multiple Values to Multiple Variables with just one line of code.

### Assign Multiple Values to multiple Variables
```Python
a, b, c = 'Coke', 'Dr. Pepper', 'Sprite'
print(a)
print(b)
print(c)
```

### Assign a Value to Multiple Variables
```Python
a = b = c = 'Soda Pop'
print(a)
print(b)
print(c)
```

### Unpacking
Unpacking refers to the process of extracting multiple values from a collection (such as a List, Tuple, or Dictionary) and assigning them to individual Variables. This is a convenient way to break apart a single iteration into its individual components.

```Python
soda_pop = 'Coke', 'Dr. Pepper', 'Sprite'
a, b, c = soda_pop
print(a)
print(b)
print(c)
```
* `a` prints `Coke` because it is the First
* `b` prints `Dr. Pepper` because it is the First
* `c` prints `Sprite` because it is the First