***
Type Casting, also known as Type-Conversion, is where you can convert one Datatype to another.
***

# Finding out the DataType
```
var b = 50;
println(b.getClass.getName)  // int 
```
# Converting Datatypes
**Byte <=> Short <=> Int <=> Long <=> Float <=> Double**

Type casting is also known as changing a Datatype to another (Such as ```Int``` to ```Float``` or ```Foat``` to Int```).

```scala
        var b: Byte = 50;
        println(b);  // 50
        println(b.getClass.getName);  // Byte
    
        var s = b.toShort;
        println();
        println(s);  //50
        println(s.getClass.getName);  // short

        var i = s.toInt;
        println();
        println(i);  // 50
        println{i.getClass.getName};  // int

        var l = i.toLong
        println();
        println(l);  // 50
        println(l.getClass.getName);  //long

        var f = l.toFloat
        println();
        println(f);  // 50.0
        println(f.getClass.getName);  // float
    
        var d = f.toDouble
        println();
        println(d);  // 50.0
        println(d.getClass.getName);  // double
    
        b = d.toByte
        println();
        println(b);  // 50
        println{b.getClass.getName}; // Back to Byte Datatype
```
_**Note: You can use ```val``` but be wary.  If the program requires you to constantly switch between one Datatype to another.  In that sort of Use-Case, it is best to use ```var``` instead.**_

