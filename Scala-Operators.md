An operator tells the compiler or interpreter to perform an action on Data or Variables.

## Arithmetic
Arithmetic operators perform mathematical calculations on numbers.  Below shows examples of Addition (+), Subtraction (-), Multiplication (*), Division (/), and Modulus (%) to get the Remainder.
```scala 
val a = 2 + 2;

val b = 2 - (-3);

val c = 3 * 3;

val d = 60 / 5;

val e = 15 % 6;
```
* `+` is Addition.  2 + 2 = 4.
* `-` is Subtraction.  2 - (-3) = 5.
* `*` is Multiplication.  3 x 3 = 9.
* `/` is Division.  60 / 5 = 12.
* `%` is Modulus (Remainder).  6 x 2 = 12.  The absolute difference between 12 and 15 is 3.

## Assignment
Assignment operators store or update values in Variables.  The basic assignment is `=`, and shorthand forms like `+=` or `-=` are available for Mutable Variables.  Immutable Variables, however, cannot be reassigned, thus cannot have Assignment Operators at all.
```scala
var x = 5;

x = x + 1;
x = x - 1;
x = x * 1;
x = x / 1;
x = x % 1;
```

This is the shorthand way to do the snippet above
```scala
var x = 5
x += 1;
x -= 1;
x *= 1;
x /= 1;
x %= 1;
```
* `x = x + 1` will give the Variable `x` a new Value of `6` because `5 + 1= 6`
* `x = x - 1` will give the Variable `x` a new Value of `5` because `6 - 1 = 5`
* `x = x * 1` will revert the Variable `x` to the previous Value of `5` because `5 x 1= 5`
* `x = x / 1` will keep the Variable `x` the `5` because `5 / 1 = 5`
* `x = x % 1` will give the Variable `x` a new value of `0` because there is no Remainder.

## Comparison
Comparison operators compare two values and return a Boolean result `true` or `false`
``` scala
val x = 5;
val y = 6;

x == y;  // is equal
x != y;  // not equal
x < y;   // less than
x > y;   // greater than
x >= y;  // greater than or equal too
x <= y;  // less than or equal too
```
* `x == y` 5 IS EQUAL to 6 is a `false` Statement.
* `x != y` 5 NOT EQUAL to 6 is a `true` Statement 
* x < y;   // 5 LESS THAN 6 is a `true` Statement
* x > y;   // 5 GREATER THAN 6 is a `false` Statement
* x >= y;  // 5 GREATER THAN OR EQUAL TO 6 is a `false` Statement
* x <= y;  // 5 LESS THAN OR EQUAL TO 6 is a `true` Statement


## Logical
Logical operators are used with Boolean values to combine or invert conditions.

val x = 1
val y = 0

val result = x && y   // ❌ ERROR: type mismatch
The compiler complains because && expects Boolean operands, not Int.

How to use numbers with logical operations

If you want to involve numbers, you need to convert them to Boolean expressions:

val x = 5
val y = 10

// Compare numbers to get Booleans first
val result = (x > 0) && (y < 20)  // true
val another = (x == 0) || (y > 5) // true


(x > 0) and (y < 20) produce Booleans, which can be combined with && or ||.

So for your wiki, you could add a note like:

Note: Logical operators do not operate directly on numbers. You must first create Boolean expressions from numeric comparisons.

