### CSV File or TXT
```Python
import pandas

df = pandas.read_csv(Location of csv or txt file)
print(df)
```

### Excel
```Python
import pandas

df = pandas.read_xlsx(Location of Excel File)
print(df)
```

### First / Last Ten Rows
```Python
print( df.head(10) )
print( df.tail(10) )
```

### List Headers (Column Names)
```Python
print( df.columns )
```

### Read specific column(s) of data
```Python
print( df[["Name", "Type 1", "Type 2"]] )
```

### Read Specific Row
```Python
print( df.loc[1] )
```
* Above will output the second row

```Python
print( df.loc[1:4] )
```
* Above will output rows 2 - 4 only.

### Get Specific Cell Data
```Python
print( df.iloc[2,1] )
```

### List all rows by applying Filter
```Python
print( df.loc[df["Type 1"] == "Fire"] )
```