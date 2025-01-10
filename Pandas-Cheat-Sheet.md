# Loading Data into Pandas
## Loading a CSV File 
```Python
import pandas as pd

df = pd.read_csv(Location\\of\\csv\\file.csv)
print(df)
```
* `import pandas as pd` will import the Pandas Module
   * The `pd` Variable is used to access its Methods instead of `pandas`.
* `df = pd.read_csv(Location of csv file)`
  * `df` is the name of a Variable for the Data Frame passed.  This can be named anything you want.  For convention purposes, `df` is best practice.
  * `pd.read_csv` is a Method used to read a Comma-Separated (CSV) file in Python.
  * `(Location\\of\\csv\\file)` is the location of the CSV file stored on your device.
  * `print(df)` will send the Data Frame as Output to the console starting at Index 0 (First Row)

**If you choose to omit a variable when importing Pandas, you would have to use the snippet** `df = pd.read_csv(Location\\of\\csv\\file)` **contrary to the example above.**

## Loading a txt File
Importing a text file uses the same property as a CSV file.  However, you would need to inspect the file and figure out what is used as a Delimiter.  A Delimiter is one or more characters that separate Strings of text.  You specify this with the `delimiter` Variable.  If none is specified, then Pandas will interpret each cell of data with a comma by default.

Common Delimiter characters are `,` `|` `/` `\` but it can be anything, even `$` and `#` symbol
```Python
import pandas

df = pandas.read_csv(Location\\of\\txt\\file.txt)
print(df)
```

## Example of Delimiter file
```
#|fName|lName|Gender|Address|Phone #
john|doe|male|123 street|555-1234
jane|smith|female|321 street|555-4321
bill|gates|male|987 street|555-9876
```
* In the above example, the Output will be 4 Rows of Data and Six Columns (The First Row are the Headers and the First Column is known as the Index Column.  When a Script or Program reads the data and encounters a Vertical Bar (Or Pipe), it knows that one data item has ended, and another begins.

Output:
```
  First_Name Last_Name  Gender     Address   Phone #
0       John       Doe    Male  123 street  555-1234
1       Jane     Smith  Female  321 street  555-4321
2       Bill     Gates    Male  987 street  555-9876
```


## Loading an Excel file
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