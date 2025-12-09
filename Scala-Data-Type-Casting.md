Type Casting is where you can convert one Datatype to another.  This is also known as Type-Conversion.

# Finding out the DataType
```scala
var i = 50;
println(i.getClass.getName)
```
* In the above Example, ```var i``` is of `Int` Datatype.

# Converting Datatypes
**Byte <=> Short <=> Int <=> Long <=> Float <=> Double**

Type casting is also known as changing a Datatype to another.  Bellow are examples of how Data Conversion is possible.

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