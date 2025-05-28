Python offers multiple ways to format strings, primarily:
* printf-style formatting using %
* str.format() method (introduced in Python 2.7 and 3.0)

## Format Codes for `printf`-style formatting
Code | Usage
 --- | ---
%s | Strings
&d | Integers
&f | Floats

```Python
name = "Alice"
age = 30
money = 3.25
print("My Name is %s. I am %d years old.  I have $%f" % (name, age, money))
```
In the above example, use the `%s` Format Code to denote a String Value, which is `Alice`.  To denote the age, use the `%d` Format Code.  Since the `money` variable holds a `Float` value, use a `%f` Format Code.  However, when you run the code, the value `3.250000` you see in Console may be undesirable.

With the `%f` Format Code, you can tell Python how many digits after the decimal to display.  After the `%` symbol, add a period followed by the number of digits that you want.  In the case of Money, `%.2f` will suffice.

```Python
name = "Alice"
age = 30
money = 3.25
print("My Name is %s. I am %d years old.  I have $%.2f" % (name, age, money))
```
While a `print` statement is about **Showing* Output (Strings, Integers, etc), you can think of a printf-style formatting String as "How it is built" or "How to display it."

It is great for simple formatting of Output, but if you have a lot of data to display on one line, it can get cumbersome quickly.

## `str.format()` method
This was introduced in earlier days of Python, and it is still used in Python today.

You would use Curly Brackets as placeholders for your variables and add `.format()` with the Variables enclosed in Parenthesis.  Be wary of how many you issue in the `print` statement` because you will get an index error if it does not match what is in the Tuple.
```Python
name = "Alice"
age = 30
money = 3.25
print("My Name is {}. I am {} years old.  I have ${}".format(name, age, money))
```

You can also use Positional and Keyword Arguments as well enclosed in parenthesis.  Be wary of the positional elements to produce desirable results.  For the Keywords, it doesn't matter as much with the cost of readability.
```Python
print("My Name is {0}. I am {1} years old.  I have ${2}".format("Alice", 30, 3.25))
```
```Python
print("My Name is {name}. I am {age} years old.  I have ${money}".format(age = 30, money=3.25, name = "Alice"))
```

For something more advanced, you can use padding, alignment and even Number Formatting using Format Specification by beginning with a Colon `:`.
Alignment | Code
----------| -----
Left | <
Center | ^
Right | >
```Python
print("{:^79}".format("Dungeons and Dragons"))
print("{:>79.2f}".format(3.14159))
```
* The first line of code will format (Center-Alignment) the String `Dungeons and Dragons` within a Whitespace Limitation of 79 Characters in Length.
* The second line of code will format the number of Pi (3.14159) by two decimal places regardless of the length of the Value.

## f-strings
However, if you are using the latest version of Python 3.6+, you can use f-strings.  This increases performance of the compiler and improves readability for the user.  Begin an f-string with `print(f" ")`
```Python
name = "Alice"
age = 30
money = 3.25
pi = 3.14159
print(f"My Name is {name}. I am {age} years old.  I have ${money} in my pocket and the value of Pi is {pi} but rounded to 2 decimal places is {pi:.2f}")
```