Java has a list of 8 Primitive Datatypes.  There are two ways that Java can declare these Data Types.  You can either declare them (Explicit) or the compiler will automatically infer based on the Element used. (Implicit).

## Explicit
```java
byte myByte = 120;
int myInt = 4;
long myLong = 123456789987654321L;  // `L` is required for long literals
short myShort = 32767;
double myDouble = 2.0;
float myFloat = 3.0f;  // `f` is required for float literals
boolean myBool = false;
char letter = 'D';
```

## Implicit
```Java
var myByte = (byte) 120;
var myInt = 4;
var myLong = 123456789987654321L;
var myShort = (short) 32767;
var myDouble = 2.0;
var myFloat = 3.0F;
var myBool = false;
var letter = 'M';
```
* `Byte` accepts a range between -128 and 127 **(Uses 1 Byte of RAM)**.
* `Int` accepts a range between -2,147,483,648 to 2,147,483,647 **(Uses 4 Bytes of RAM)**.
* `Long` accepts a range between -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 **(Uses 8 Bytes of RAM)**.
* `Short` accepts a range between -32,768 to 32,767 **(Uses 2 Bytes of RAM)**.
* `Double` provides approximately **15-16 decimal places of precision** **(Uses 8 Bytes of RAM)**.
* `Float` provides approximately **6-7 decimal places of precision** **(Uses 4 Bytes of RAM)**.
* `Boolean` stores either `true` or `false` **(Typically uses 1 Byte of RAM)**.
* `Char` accepts one character, based on Unicode encoding **(Uses 2 Bytes of RAM)**.

Whole Numbers are automatically treated as `int`, and Decimal Numbers default to `double` unless explicitly specified.

When using `var`, Java **infers the type** based on the assigned value, but you must use `L`, `F`, or `D` to ensure the desired type is correctly interpreted.  Without these markers, Java would assign the **default numeric type which might lead to memory inefficiencies.  

Since no one lives beyond 127 years, storing an age as `int` is considered wasteful when it comes to memory optimization.  Using `byte` is a more efficient way especially since it requires only One byte of memory instead of Four.