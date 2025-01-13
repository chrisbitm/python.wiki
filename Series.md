A Series is a one-dimensional labeled Array capable of holding any Data Type.
```Python
import pandas

series_num = pandas.Series([1,2,3,4,5])
series_word = pandas.Series(['Name',105,37.04])

print(series_num)
print(series_word)
```
```
0    1
1    2
2    3
3    4
4    5
dtype: int64
0     Name
1      105
2    37.04
dtype: object
```