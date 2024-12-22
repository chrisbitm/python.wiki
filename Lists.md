Lists in Scala are immutable.  This means that you cannot make changes to it.  You also cannot delete elements from it.

# Creation
```scala
val lst1 = List(1,2,3)
println(lst1)
```

```
List(1, 2, 3)
```

# Adding to the List
Since Lists are immutable as mentioned you cannot add to it.  However, you have to create a new List to either prepend or append new Elements to it and store it within another Variable.

## Prepend
```scala
val lst1 = List(1,2,3)
val lst2 = 0 +: lst1
println(lst1)
println(lst2)
```
```
List(1, 2, 3)
List(0, 1, 2, 3)
```

## Append
```scala
val lst1 = List(1,2,3)
val lst2 = lst1 :+ 4
val lst3 = 0 +: lst2
println(lst1)
println(lst2)
println(lst3)
```

```
List(1, 2, 3)
List(1, 2, 3, List(4, 5, 6))
List(List(7, 8, 9), 1, 2, 3, List(4, 5, 6))
```

# Combine multiple Elements into one List
```scala
val lst1 = List(1,2,3)
val lst2 = List(4,5,6)
val lst3 = List(7,8,9)
val lst4 = lst1 ++ lst2 ++ lst3
println(lst4)
```
```
List(1, 2, 3, 4, 5, 6, 7, 8, 9)
```
# ```:::``` Operator
You can also either prepend or append in sequence with a triple colon. ```::```
```scala
val lst2 = List(2,3,4);
val lst3 = List(5,6,7);
val lst4 = List(0,1);
val lst1 = lst4 ::: lst2 ::: lst3;
println(lst1);
```
```
List(0, 1, 2, 3, 4, 5, 6, 7)
```

# List Buffer
## Creation
With a ```ListBuffer()```, you can deem a mutable List.

```
var name = ListBuffer()

```
## Append
ListBuffer += item (Add to end)
item +=: listBuffer (Add to Start)

## Remove
"Buffers" the elements out of List 
ListBuffer -= (element)

Remove Specific Index
ListBuffer.remove(0)

# Delete List

# Take from List
