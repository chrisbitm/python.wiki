If you know the names of the Columns, you can easily retrieve Data from Rows of individual (ind.) Column Data from Criteria that you specify.

Assume you have loaded a Dataset in Python that contains the Columns: First Name, Age, Phone No. 
# Single Column Approach
This example will retrieve Data from One Column only.  However, it will only work for Header Names that are one word only.
```python
# Modules
import pandas

# Expressions
df = pandas.read_csv(Location of File, sep="") # If Delimiter is ',' remove sep.  Otherwise specify 
row = df.Name

# Statements (Output to Console)
print(row)
```
# Multi-Column Approach
The code below will retrieve Data from multiple Columns.  It will also work for Header Names that are more than one word as well.
```python
# Modules
import pandas

# Expressions
df = pandas.read_csv(Location of File, sep="") # If Delimiter is ',' remove sep.  Otherwise specify 
row = df[['First Name', 'Age', 'Phone No.']]

# Statements (Output to Console)
print(row)
```
It is usually more ideal to use the Multi-Column Method to retrieve Data rather than the Single-Column one.  You can also use this Method if you wanted to just retrieve Data from the one Column Only.