Scala has a list of datatypes that act as Built-In Objects.  There are two ways that Scala declares datatypes.  You can either manually set them (Explicit) or the compiler will automatically infer it by default (Implicit).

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
* ```Byte``` accepts a range between -128 and 127 **(1 Byte of RAM)**.
* ```Int``` accepts a range between -2,147,483,648 to 2,147,483,647 **(4 Bytes of RAM)**.
* ```Long``` accepts a range between -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 **(8 Bytes of RAM)**.
* ```Short``` accepts a range between -32,768 to 32,767 **(2 Bytes of RAM.**.
* ```Double``` accepts 16 digits despite decimal point. **(8 Bytes of RAM)**.
* ```Float``` accepts 7 digits despite decimal point. **4 Bytes of RAM**.
* ```Boolean``` accepts either a ```true``` or ```false``` argument.  **(1 Bit of RAM)**.
* ```Char``` accepts one character, or any ASCII value.  **(2 Bytes of RAM)**.

If a Whole Number is declared implicitly, then Scala will initialize an ```Int``` Datatype by default.  The same goes for Decimal Numbers, which are ```Double``` by default.

When implicitly declaring, use ```D```,```F```, and ```L``` to specify the desired datatype.  With that in mind, consider the limitations of those Datatypes.

The reason why it is generally a good idea to declare expressions in an explicit manner is for memory optimization and efficiency.  Consider you have stored somebody's age to a immutable value of ```x```.  It wouldn't make sense to store ```x``` in RAM with an ```Int``` Datatype.  No one lives to be over 2 billion years old, plus it wastes memory and causes your computer / server to work harder.  In this case, ```Byte``` is fine until somebody finds scientific discovery to allow someone to live passed 127 years old.

Basically, if you know the limitations of the argument declared, use the proper Datatype.  You can always edit a script later.