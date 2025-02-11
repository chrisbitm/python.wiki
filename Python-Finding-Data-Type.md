Below is a list of the Built-In Data Types below.


|   DATA TYPES   |           Examples           |
| -------------- | ---------------------------- |
| Numeric Types  |          int, float, complex |
| Sequence Types |           list, tuple, range |
| Mapping Type   |                         dict |
| Set Types      |               set, frozenset |
| Boolean Type   |                         bool |
| Binary Types   | bytes, bytearray, memoryview |
| None Type      |                     NoneType |



You can determine the Data type of a Variable or Value using the built-in `type()` Function.  There are various ways that you can use this.


```Python
number = 42
find_type = type(number)
print(find_type)

text = "Hello, World!"
find_type = type(text)
print(find_type)

my_list = [1, 2, 3, 4, 5]
find_type = type(my_list)
print(find_type)

my_dict = {'name': 'Alice', 'age': 30}
find_type = type(my_dict)
print(find_type)
```