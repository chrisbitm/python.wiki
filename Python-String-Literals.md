When it comes to single and double quotes in Python, both are used to create string literals, and there's no functional difference between the two. It's mostly a matter of style and personal preference.  It doesn't matter if you use one or the other.  It is, however, more important to keep consistency. 

If you need to wrap quotes around a word in a String Literal, you have to use the other set of Quotes so that Python knows that the Literal isn't terminated.
## Single Quote Method `' '`
```Python
message = 'She said, "Hello!"'
print(message)
```

## Double Quote `" "`
```Python
message = "She said, 'Hello!'"
print(message)
```

## Triple Quote (Multi-Line)`"""` 
```python
multi_line_string = """This is a
multi-line string"""
```

The Tripe Quote example above will probably not output the String to Console as intended. Using the Escape Character `\` will deem more positive results.  Using an Escape Character `\` will alleviate this problem if it arises.

```python
multi_line_string = """This is a \
multi-line string"""
```