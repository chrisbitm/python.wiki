Concatenation refers to the process of joining two or more strings into a single string of data. This is a common operation when dealing with text and string manipulation. Different programming languages offer various ways to concatenate strings.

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
* Notice that there is no space between `Good` and `Bye`
* Instead of the mathematical expression `123 + 456`, it is combining `123` and `456` into one String.

Below is a simple print statement on how to use a Print Statement to display a String with a Value.
```scala
var name: String = "Yoda";
var age: Short = 900;

println("My name is " + name + " and I am " + age + " years old")
```
```
My name is Yoda and I am 900 years old
```
# Concat() Method
You can also use the ```concat()``` property to Concatenate Strings together.
```scala
val str1 = "Good";
val str2 = "Bye";
val num1 = "123";
val num2 = "456";

println( str1.concat(str2) );
println( str2.concat(str1) );

println( num1.concat(num2) );
println( num2.concat(num1) );
```
```
GoodBye
ByeGood
123456
456123
```