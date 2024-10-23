# Concatenation of Strings
```concat``` will concatenate two strings together.
```scala
var s1: String = "Hello ";
var s2: String = "World!";
var phrase = s1.concat(s2);
println(phrase);  // <-----> prints Hello World!
```
An alternative could be something like this.
```scala
println("Hello" + ", " + "World!") <-> prints Hello, World
```


# length
```length``` will give you the length of a string (Including spaces and special characters).

```scala
var s1: String = "Hello World!"
println(s1.length) // <--------> prints 11
```