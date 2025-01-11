Depending how you would want to load a file into Pandas, you need to inspect the file to determine what is used as a Delimiter.  A Delimiter is one or more characters that separate Strings of Text.  You specify this with either the `delimiter` or `sep` Variable.  If none is specified, the Module will interpret each cell of data with a comma by default.

# Example of Delimiter file 
```
First_Name|Last_Name|Gender|Address|Phone Number
john|doe|male|123 street|555-1234
jane|smith|female|321 street|555-4321
bill|gates|male|987 street|555-9876
```

# Loading Data into Pandas

## Loading a txt File and Comma-Separated (CSV) File.
Assuming you saved the above code into a text editor such as Notepad.exe, you can use the below code to transform the data.
```Python
import pandas as pd

df = pd.read_csv("Location\\of\\file", sep = "|")
print(df)
```
* `import pandas as pd` will allow you to use the Pandas Module in your Script.
* The Module is passed to the Variable is used to access its Methods instead of `pandas` for ease of use.
* `df = pd.read_csv(Location of csv file)`
  * `df` is the name of a Variable for the Data Frame.  This can be named anything you want.  For convention purposes, `df` is best practice.
  * `pd.read_csv` is a Method used to read a Comma-Separated (CSV) file in Python.
  * `(Location\\of\\txt\\file)` is the location of the CSV file stored on your device.

## Loading a CSV File
The code  
```Python
import pandas as pd

df = pd.read_csv("Location\\of\\csv\\file.csv", sep="|")
print(df)
```


**If you choose to omit a variable when importing Pandas, you would have to use the snippet** `df = pd.read_csv(Location\\of\\csv\\file)` **contrary to the example above.**






## Loading an Excel file
```Python
import pandas

df = pandas.read_excel(Location of Excel File)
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

### Get Specific Row
The `iloc` Property stands for Integer Lock and its used for index-based selection.  
```Python
print( df.iloc[1] )
```

```Python
print( df.loc[1] )
```
* If getting data from one row, `iloc` vs `loc` doesn't matter much.  However, when it comes to slicing you can get different results.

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