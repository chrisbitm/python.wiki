In Python, the range() function is used to generate a sequence of numbers. It is commonly used in loops, especially for loops, to iterate over a sequence of numbers efficiently. The range() function returns a special type called a range object, which is an immutable sequence of numbers.

# Syntax
```Python
range(start, stop, step)
```
* `start`
  * The starting number of the sequence (inclusive). If not provided, the default is 0.
* `stop`
  * The ending number of the sequence (exclusive). The sequence stops up UNTIL this value.
* `step`
  * The difference between each number in the sequence. The default is 1.

## Basic Use
To print out a sequence of Integers.  If only one Parameter is given, the `start` and `step` is set to 1.
```Python
for i in range(10):
    print(i)
```
