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

Below is a simple print statement on how to use a Print Statement to display a String with a Value.
```scala
var name: String = "Yoda";
var age = Short = 900
```
```scala
// My name is Yoda and I am 900 years old //
println("My name is " + name + " and I am " + age " years old")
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