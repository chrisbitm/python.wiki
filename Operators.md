An Operator is a Keyword that tells the compiler or interpreter to perform a specific operation. Operators are used to manipulate Data and Variables. 

## Arithmetic
```scala 
val a = 2 + 2;    // 2
val b = 2 - (-3); // 5
val c = 3 * 3;    // 9
val d = 60 / 5;   //12
val e = 15 / 6;   // 3
```
* ```+``` is Addition.  2 + 2 = 4.
* ```-``` is Subtraction.  2 - (-3) = 5.
* ```*``` is Multiplication.  3 x 3 = 9.
* ```/``` is Division.  60 / 5 = 12.
* ```%``` is Modulus (Remainder).  6 does not go into 15.  6 x 2 = 12.  Add 3 to that equals 15.

## Assignment
```scala
var x = 5;

x += 1;  // 6
x -= 1  // 5
x *= 1; // 5
x /= 1; // 5
x %= 1; // 0
```
* ```x = 5``` at the start.
* ```x += 1``` is the same as saying ```x = x + 1```.  The answer is 6 because ```5 + 1= 6```
* ```x -= 1``` is the same as saying ```x = x - 1```.  The answer is 4 because ```6 - 1 = 5```
* ```x *= 1``` is the same as saying ```x = x * 1```.  The answer is 6 because ```5 x 1= 5```
* ```x /= 1``` is the same as saying ```x = x / 1```.  The answer is 6 because ```5 / 1= 5```
* ```x %= 1``` is the same as saying ```x = x % 1```.  The answer is 6 because ```5 % 1= 0```

## Comparison 
``` scala
val x = 5;
val y = 6;

x == y;  // false
x != y;  // true
x < y;   // true
x > y;   // false
x >= y;  // false
x <= y;  // true
```

| Operator | Description | Example |
| :---: | :---: | :---: |
| && | Is Equal | 5 == 5 
| || | Not Equal | 5 != 6
| > | Greater Than | 6 > 7

## Logical
&&& <= AND
| || <= OR
! <= NOT (Negation)
```