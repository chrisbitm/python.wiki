***
There are two categories of Data Types in Scala.  They are called Primitive and Non-Primitive.  There are two ways to declaration.  This is Explicit and Implicit and they work for both Primitive and Non-Primitive types of data.

# Primitive

There are two ways that Scala declares datatypes.  You can either manually set them (Expicit) or the compiler will automatically infer it by default (Implicit).

## Explicit
```scala
val myByte: Byte = 120;
val myInt: Int = 4;
val myLong: Long = 123456789987654321;
val myShort: Short = 32767;
val myDouble: Double = 2.0;
val myFloat: Float = 3.0;
val myBool: Boolean = false;
val letter: Char = 'D';
```

## Implicit
```scala
val myByte = 120;
val myInt = 4;
val myLong = 123456789987654321L;
val myShort = 32767;
val myDouble = 2.0D;
val myFloat = 3.0F;
val myBool = false;
val letter = 'M';
```
* ```Byte``` can accept a range between -128 and 127 **(1 Byte of RAM)**.
* ```Int``` can accept a range between -2,147,483,648 to 2,147,483,647 **(4 Bytes of RAM)**.
* ```Long``` can accept a range between -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 **(8 Bytes of RAM)**.
* ```Short``` can accept a range between -32,768 to 32,767 **(2 Bytes of RAM.**.
* ```Double``` can accept 16 digits **(Before and after the decimal point.  8 Bytes of RAM)**.
* ```Float``` can accept 7 digits **(Before and after the decimal point.  4 Bytes of RAM**.
* ```Boolean``` accetps either a ```true``` or ```false``` value.  **(1 Bit of RAM)**.
* ```Char``` accepts one character, or any ASCII value.  **(2 Bytes of RAM)**.

If a Whole Number is declared implicitly, then Scala will initialize an ```Int``` Datatype, and if a Decimal number is declared implicitly, then it will be initialized as a ```Double``` by default.

Use ```D```,```F```, and ```L``` to specify the right Datatype when implicitly declaring expressions.  With that in mind, consider the limitations of those Datatypes.

The reason why it is generally a good idea to declare expressions in an explicit manner is for memory optimization and efficiency.  Consider you have stored somebody's age to a ```x```.  It wouldn't make sense to store 'Age' in RAM with an ```Int``` Datatype since no one lives to be over 2 billion years old, plus it wastes memory.  In this case, ```Bye``` is fine until somebody finds scientific discovery to allow someone to live passed Age: 127.

# Non-Primitive

## Strings
```scala
val str1: String = "Game Over!"
```
```scala
val str1 = "Game Over!"