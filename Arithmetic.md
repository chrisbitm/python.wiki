[EVENTUALLY DELETE]
[COPY & PASTE TO OTHER ON-TOPIC PAGES]

# Values vs Variables

Consider the syntax below:

```scala
val x;
var y;
```
OR
```scala
final val x;
var y;
```

* ```val x``` and ```final val x``` are considered immutable.  This means that the value of 'x' can not be changed and will remain the same.
* ```var y``` is considered mutable.  This means that the value of 'y' can be changed at any time the programmer sees fit.

It is generally a good idea to have your immutable values to be in all caps to show that it is a Constant that will never change, but it isn't necessary.  It is just good practice.

# Datatypes
There are two ways that Scala declares datatypes.  You can either manually set them (Expicit) or the compiler will automatically infer it by default (Implicit).  Consider the following below and keep note of its limits: 

## Explicit
```scala
val myByte: Byte = 120;
val myInt: Int = 4;
val myLong: Long = 123456789987654321;
val myShort: Short = 32767;
val myDouble: Double = 2.0;
val myFloat: Float = 3.0;
```
is the same as:

## Implicit
```scala
val myByte = 120;
val myInt = 4;
val myLong = 123456789987654321L;
val myShort = 32767;
val myDouble = 2.0D;
val myFloat = 3.0F;
```
* ```Byte``` can accept a range between -128 and 127 **(Count: 3 digits)**.
* ```Int``` can accept a range between -2,147,483,648 to 2,147,483,647 **(Count: 10 digits)**.
* ```Long``` can accept a range between -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 **(Count: 18 digits)**.
* ```Short``` can accept a range between -32,768 to 32,767 **(Count: 5 digits)**.
* ```Double``` can accept 16 digits **(Before and after the decimal point)**.
* ```Float``` can accept 7 digits **(Before and after the decimal point)**.

**_Note: If a Whole Number is declared implicitly, then Scala will initialize an ```Int``` Datatype, but if a Decimal number is declared implicitly, then it will be initialized as a ```Double``` by default._**

**_Use ```D```,```F```, and ```L``` to specify the right Datatype when initializing both Values and Variables.  With that in mind, consider the limitations of those Datatypes_**

**_The reason why it is generally a good idea to declare variables in an explicit manner is for memory optimization and efficiency.  Consider if you have a database full of records with an 'Age' field.  It wouldn't make sense to store 'Age' in RAM with an ```Int``` Datatype since no one lives to be over 2 billion years old._**

**_Another example as to why this may matter is as follows:_**
# Simple Mathematics vs Concatenation
```scala
object Math {
    def main (args: Array[String]) = {
        var x = 20;
        var y = 30;
        
        println(x + y);  // Answer: 50
        println(x - y);  // Answer: -10
        println(x * y);  // Answer: 600
        println(x / y);  // Answer: 0
    }
}
```
In the above example, the reason why ```x / y``` gives an answer of 0 is because the declaration of ```x``` and ```y``` are of the ```Int``` Datatype and 0 is considered a Whole Number.  This is no error considering the program ran as intended, but there is a way to give a more desirable result with an extra line of code.

# TypeCasting

## Finding out the DataType
```
var b = 50;  // Initializes variable b with value of 50
println(b.getClass.getName)  // prints out int 
```
## Converting Datatypes

**Byte <=> Short <=> Int <=> Long <=> Float <=> Double**

Type casting is also known as changing a Datatype to another (Such as ```Int``` to ```Float``` or ```Foat``` to Int```).  Consider the below code.
```scala
var b: Byte = 50;
println(b);  // Prints 50 as a Byte Datatype

var s = b.toShort
println(s);  // Prints 50 as Short Datatype

var i = s.toInt
println(i);  // Prints 50 as Int Datatype

var l = i.toLong
println(l);  // Prints 50 as Long DataType

var f = l.toFloat
println(f);  // Prints 50.0 as Float Datatype

var d = f.toDouble
println(d);  // Prints 50.0 as Double Datatype

b = d.toByte
print(b);  // Prints 50 back to a Byte Datatype
```
_**Note: You can use ```val``` but be vary of it if the program requires you to constantly switch between one Datatype to another.  In that sort of Use-Case, use ```var``` instead to initialize your Variables.**_

