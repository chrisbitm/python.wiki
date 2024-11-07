String Interpolation is a way to format Print Statements to give it a more desirable result.
# + Operator
```scala
var name: String = "Yoda";
var age: Short = 900;

println("My Name is " + name + " and I am " + age + " Years old.");
```
```
My name is Yoda and I am 900 years old
```
# s-Interpolator
Prepending an 's' inside both a ```print()``` and ```println``` statement, you can use $ for the variable name instead of a ```+``` 
```scala
 var name: String = "Yoda";
    var age: Short = 900;
    val str1: String = "Game Over for you!";

    println(s"My Name is $name and I am $age years old.");
    print(s"$str1");
```
```
My Name is Yoda and I am 900 years old.
Game Over for you!
```
* The above example ```$name``` and ```$age``` act as placeholders for the expressions.

# f-Interpolator
Prepending an 'f' inside both a ```print()``` and ```println``` statement, you append a ```%``` Operator followed by an ```s```, ```d``` or ```f```.
```scala
val name = "Alice";
val bookCost = 877.99;
val pocket = 1300.5F;
val age = 900;
   
println(f"My name is $name%s take liking a book costing $bookCost%.2f");
println(f"$name%s has enough in pocket.  $pocket%s can cover");
println(f"About Yoda man who is $age%d years old");
```
```
My name is Alice take liking a book costing 877.99
Alice has enough in pocket.  1300 can cover
```
```scala
val name = "Alice";
val bookCost = 877.99;
val pocket = 1300.5F;
val age = 900;

println(f"My name is $name%s take liking a book costing $bookCost%.2f");
println(f"$name%s has enough in pocket.  $pocket%.2f can cover");
println(f"About Yoda man who is $age%d years old.");
```
```
My name is Alice take liking a book costing 877.99
Alice has enough in pocket.  1300.50 can cover
About Yoda man who is 900 years old.
```
* ```%s``` is used to format strings
* ```%.2f``` is used to format Floating-Point Numbers to two decimal places.
* ```%d``` is used to format a digit as is.