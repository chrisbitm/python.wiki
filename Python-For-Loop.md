A For loop in Python is used to iterate over a sequence (like a List, Tuple, Dictionary, String, or Range).

```python
numbers = 1, 2, 3, 4, 5

for i in numbers:
  print(i)
```
* The variable `i` is used as the iterator.
* `numbers` is a Tuple, so it loops Five times printing out Integers 1 - 5. 

Any variable can be an iterator.  For instance:

```Python
alphabet = 'abcdefghijklmnopqrstuvwxyz'
for vowels in ['a','e','i','o','u']:
  print(vowels)
```

Loop over a list: