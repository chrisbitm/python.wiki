An Operator is a Keyword that tells the compiler or interpreter to perform a specific operation. Operators are used to manipulate Data and Variables. 

## Arithmetic
```scala 
// a = 4
val a = 2 + 2; // a: Int = 4

// b is (-5)
val b = 2 - (-3);

// c = 9
val c = 3 * 3;

// d = 60
val d = 60 / 5;

// e = 3
val e = 15 % 6;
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
* ```x -= 1``` is the same as saying ```x = x - 1```.  The answer is 5 because ```6 - 1 = 5```
* ```x *= 1``` is the same as saying ```x = x * 1```.  The answer is 5 because ```5 x 1= 5```
* ```x /= 1``` is the same as saying ```x = x / 1```.  The answer is 5 because ```5 / 1= 5```
* ```x %= 1``` is the same as saying ```x = x % 1```.  The answer is 0 because there is no remainder.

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
* `x == y` 5 is NOT equal to 6
* `x != y` 5 IS NOT equal 
* x < y;   // true
* x > y;   // false
* x >= y;  // false
* x <= y;  // true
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