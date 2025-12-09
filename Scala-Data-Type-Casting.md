Type Casting (or Type Conversion) in Scala means converting a value from one datatype to another, such as from Int to Double or from Byte to Int.

# Finding out the DataType
```scala
var i = 50;
println(i.getClass.getName)
```
* In the above Example, ```var i``` is of `Int` Datatype.  The `getClass.getName` is used to check the Data Type of a Variable / Value. 

# Converting Datatypes
**Byte <=> Short <=> Int <=> Long <=> Float <=> Double**

Type casting is also known as changing a Datatype to another.  Below are examples of how Data Conversion is possible.  The reason as to why different variables are used is because once a Data Type has been declared, it cannot be changed.  However, the value does.

```scala
var b: Byte = 50;
println(b);
println(b.getClass.getName);
    
var s = b.toShort;
println(s);
println(s.getClass.getName);

var i = s.toInt;
println(i);
println{i.getClass.getName};

var l = i.toLong;
println(l);  // 50
println(l.getClass.getName);

var f = l.toFloat
println(f);  // 50.0
println(f.getClass.getName);
    
var d = f.toDouble;
println(d);  // 50.0
println(d.getClass.getName);
```

### Example
In Scala, Casting converts the Value, not the Variable.  Once a variable has a Data Type, it cannot change to another type.  Use a different Variable to hold the converted Value.
```Scala
var b: Int = 50
b = b.toByte
```
* The variable `b` remains an `Int` Data Type because its Data Type was already chosen when it was declared.