Comments are a way to add notes or explanations to your Code. It is incredibly useful for several reasons.  It helps explain what the code does, which promotes readability.  It can also be used to make it easier to understand the logic and purpose for a Code Block.  It can also be used for debugging code so you can identify and fix issues more efficiently.

In Python, Comments are written using the `#` symbol and everything after it is omitted from execution.


# Single-Line Comments
You can have the Comment above or next to code or both if you prefer.

```Python
# Print "Hello World"
print("Hello World")
```

```Python
# Add the sum of Two Numbers
a = 3
b = 6
print(a+b) # <- Output: 9
```

# Multi-Line Comments
Multi-Line Comments are great for explaining your code.
```Python
## This is a multi-line comment
 # It spans multiple lines
## Each line starts with a hash symbol
```
You can also use the Triple Quotes to isolate a Code Block
```Python 
"""
This is a multi-line comment.
It spans multiple lines.
This is typically used for docstrings but can also be used for comments.
Anything within Triple Quotes will not run.
"""

```