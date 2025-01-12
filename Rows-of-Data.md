# Viewing Rows of Data
If you ever used a Terminal (Or Command Prompt, Console) on a Unix Machine, you would be familiar with the `head` and `tail` Property. 

## Head
```python
import pandas

df = pandas.read_csv("C:\\Users\\Christopher Brill\\Desktop\\wiki.csv", sep="|")

anfang = df.head()

print(anfang)
```
## Tail
```python
import pandas

df = pandas.read_csv("C:\\Users\\Christopher Brill\\Desktop\\wiki.csv", sep="|")

ende = df.tail()

print(ende)
```
In both of the above Examples, if you do not pass a Parameter (Number of rows), you will get either the First Five or Last Five Rows by default.