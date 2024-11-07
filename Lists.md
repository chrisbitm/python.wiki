Lists in Scala are immutable.  This means that it doesn't matter if you pass ```var``` or `val``` to it.  

# Make List
```scala
val lst1 = List(1,2,3)
println(lst1)
```

```
List(1, 2, 3)
```

# Append to List
```scala
val lst1 = List(1,2,3)
val lst2 = lst1 :+ 4
println(lst1)
println(lst2)
```
```
List(1, 2, 3)
List(1, 2, 3, 4)
```
# List Buffer
you have to import ```scala.collection.mutable.ListBuffer``` into your script at the top.  This basically makes a List immutable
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

# Delete List

# Take from List