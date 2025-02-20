# Headers (Column Names)
```Python
# Modules
import pandas as pd

# Expressions
df = pd.read_csv(Location of file, sep=" ") # If Delimiter is ',' remove sep=" " Otherwise specify 
headers = df.columns

# Output
print(headers)
```

# Single Column Approach
This example will retrieve Data from One Column only.  However, it will only work for Header Names that are one word only and will omit the Header.
```python
# Modules
import pandas

# Expressions
df = pandas.read_csv("C:\\Users\\Christopher Brill\\Documents\\pokemon_data.csv")
row = df.Name

# Statements (Output to Console)
print(row)
```




### Read specific column(s) of data
```Python
# Modules
import pandas as pd

# Expressions
df = pd.read_csv(Location of file, sep=" ") # If Delimiter is ',' remove sep=" " Otherwise specify 
retrieve = df[["Name", "Age", "State"]] 

# Output
print(retrieve)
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