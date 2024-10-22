# Variables

Consider the syntax below:

```scala
val x;
var y;
```
* ```val x``` is considered immutable.  This means that the value of 'x' can not be changed and will remain the same.
* ```var y``` is considered mutable.  This means that the value of 'y' can be changed at any time the programmer sees fit.


# Datatypes
There are two ways that Scala declares datatypes.  You can either manually set them (Expicit) or the compiler will automatically infer it by default (Implicit).  Consider the following below and keep note of its limits: 

### Explicit
```scala
val myByte: Byte = 120;
val myInt: Int = 4;
val myLong: Long = 123456789987654321;
val myShort: Short = 32768;
val myDouble: Double = 2.0;
val myFloat: Float = 3.0;
```
is the same as:
### Implicit
```scala
val myByte = 120;
val myInt = 4;
val myLong = 123456789987654321;
val myShort: Short = 1;
val myDouble: Double = 2.0;
val myFloat: Float = 3.0;

```
* ```Byte``` can accept a range between -128 and 127 (Count: 3 digits).
* ```Int``` can accept a range between -2,147,483,648 to 2,147,483,647 (Count: 10 digits).
* ```Long``` can accept a range between -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 (Count: 18 digits).
* ```Short``` can accept a range between -32,768 to 32,767 (Count: 5 digits).
* ```Double``` can accept 16 digits (Before and after the decimal point).
* ```Short``` can accept 7 digits (Before and after the decimal point).