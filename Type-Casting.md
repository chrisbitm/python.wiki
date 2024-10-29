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
    
    println(b);  // Prints 50
    println(b.getClass.getName);
  
    var s = b.toShort;
    println();
    println(s);
    println(s.getClass.getName);

    var i = s.toInt;
    println();
    println(i);
    println(i.getclass.getName);

    var l = i.toLong
    println();
    println(l);
    println(l.getClass.getName);

    var f = l.toFloat
    println();
    println(f);  // Prints 50.0 as Float Datatype
    println(f.getClass.getName);
    
    var d = f.toDouble
    println();
    println(d);  // Prints 50.0 as Double Datatype
    println(d.getClass.getName);
    
    b = d.toByte
    println();
    print(b);  // Prints 50 back to a Byte Datatype
    println(b.getClass.getName);
```
_**Note: You can use ```val``` but be vary of it if the program requires you to constantly switch between one Datatype to another.  In that sort of Use-Case, use ```var``` instead to initialize your Variables.**_

