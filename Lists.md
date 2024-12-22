Lists in Scala are immutable.  This means that you cannot make changes to it.  You also cannot delete elements from it.

# Make List
```scala
val lst1 = List(1,2,3)
println(lst1)
```

```
List(1, 2, 3)
```

# Append to List
You can append to a List.  Since Lists are immutable as mentioned you would have to create another Variable and store a previous list plus the Element that you want to add. 
```scala
val lst1 = List(1,2,3)
val lst2 = lst1 :+ 4
val lst3 = lst2 +: 0
println(lst1)
println(lst2)
```
```
List(1, 2, 3)
List(1, 2, 3, 4)
```
* ```:+``` operator adds an Element to the end
```scala
val lst1 = List(1,2,3)
val lst2 = lst1 :+ List(4,5,6)
val lst3 = List(7,8,9) +: lst2
println(lst1)
println(lst2)
println(lst3)
```
```
List(1, 2, 3)
List(1, 2, 3, List(4, 5, 6))
List(List(7, 8, 9), 1, 2, 3, List(4, 5, 6))
```
# ```++``` Operator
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
You can prepend with this
```scala
val lst2 = List(2,3,4);
val lst3 = List(5,6,7)
val lst1 = lst3 ::: lst2;
println(lst1)
```
```
List(5, 6, 7, 2, 3, 4)
```

# List Buffer
## Creation
you have to import ```scala.collection.mutable.ListBuffer``` into your script at the top.  This basically makes a List immutable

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
