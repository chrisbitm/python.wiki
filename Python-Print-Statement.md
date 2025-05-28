In Python, the `print` statement is used to output Data to the Console. It can display Text, Numbers, among other Data Types.

```Python
# Variables
greeting = "Hello, There!"
name = "Alice"
age = 12
x = 3.25

print(greeting)
print(name)
print(age)
print(x)
print("My name is", name, "and I am", age, "years old")
```

`print` will break into a new line of Output in Console by default.  To add empty lines of space, there are two methods that you can use.
```Python
print("Hello, There!")
print()
print("What is up?").
```

```Python
print("Hello There! \n")
print("What is up?")
```

## Optional Parameters
### sep
The sep parameter in Python’s print() controls what goes between the multiple arguments you pass.

If you execute the code below, it will display words of fruit with no commas.
```Python
print("apple", "banana", "cherry")
```

But, if you add `sep=", "` you will get a comma plus an additional space before each word of fruit.
```Python
print("apple", "banana", "cherry", sep=", ")
```

Note that this doesn't work with concatenation.  The `sep` keyword works only with multiple Arguments.  It is ignored if there is only one.
```Python
print("Hello", sep="---")
```

### end
The end parameter in Python’s print() function controls what is printed after all the items you pass.

The below code will give you the words `Hello` and `World` on two lines.  Adding `end="\n"` will produce the same effect.
```Python 
print("Hello")
print("World")
```
But if you add `end = " "` at the end of the first print statement will generate `Hello World` on one line.
```Python 
print("Hello", end=" ")
print("World")
```