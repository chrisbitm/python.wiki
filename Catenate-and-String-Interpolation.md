Concatenation is where you can combine two strings together.  You can use the ```+``` operator to achieve this.  It can also be used in print statements to display various values of Type.
# + Operator
Concatenate doesn't add Numbers together, even if the Numbers are interpreted as Strings.
```scala
val str1 = "Good";
val str2 = "Bye";
val num1 = "123";
val num2 = "456";

println(str1 + str2);
println(num1 + num2);
```
```
GoodBye
123456
```


# Concat() Method
You can also use the ```concat()``` Method to Concatenate Strings.
```scala
val str1 = "Good";
val str2 = "Bye";
val num1 = "123";
val num2 = "456";

println( str1.concat(str2) );
println(num1.concat(num2) );
```
```
GoodBye
123456
```

Below is a simple print statement on how to use a Print Statement to display a String with a Value.
```scala
var name: String = "Yoda";
var age = Short = 900
```
```scala
// My name is Yoda and I am 900 years old //
println("My name is " + name + " and I am " + age " years old")
```
## s-interpolator
Prepending an 's' inside both a ```print()``` and ```println``` statement, you can use $ for the variable name instead of a ```+``` 
```scala
// My name is Yoda and I am 900 years old //
println(s"My name is $name and I am $age years old")
```
* The above example ```$name``` and ```$age``` act as placeholders for your Variables.
## F-Interpolator
Prepending an 'f' inside both a ```print()``` and ```println``` statement, you can also use $ for the variable name instead of a ```+```.  But, you must tell  



You can also use the s-interpolator for arbitrary expressions.
```scala
println(s"100 times 3 = ${100 * 3}") // 300
```
* The above example shows an arbitrary expression being evaluated inside the ```${}``` encapsulated within the ```println()``` statement.
```scala
println(s"This book costs $$12.55!") // This book costs $12.55
```
* If you need to use a currency symbol, use double ```$```
```
```
```
```
```
```
```