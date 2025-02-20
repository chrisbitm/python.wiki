***
If Statements are Boolean expressions that execute code based on a condition that is met.  Technically, you can also have an If statement that only evaluates to ```true``` as well.  Many conditions can be passed to an If statement.  You can also have nested If Statements.
***

# Syntax
## if condition (Basic Form)
```
if (condition) {
   statements execute 
   if Condition is true
}
```

## if-else
```
if (condition) {
   statements execute 
   if true 
} else {
   statements execute
   if false
}
```

## else if - else
```
if (condition) {
   statement execute 
   if true 
} else if (condition) {
   statement execute 
   if THIS is true
} else {
   statement execute 
   if none are true
}
```

## Nested If
```
if (condition) {
    if (condition#2) {
        statement execute if true
} else if (other condition) {
    statement if true
} else {
    statement if false
    }
}
```

# Examples
```scala
val x: Byte = 20;
val y: Byte = 30;
val z: Byte = 10+10
val str1: String = "Game Over!";
```
```
if (x < y) {
   println("20 is less than 30");
}
```
* In the above example, the ```println()``` statement will execute because 20 is less than 30.

```scala
if (x > y) {
   println("20 is greater than 30"); 
} else {
   println("20 is less than 30");
}
```.
* The else statement is exectuted since 20 is less than 30.

```scala
if (x > y) {
   println("20 is greater than 30") 
} else if (x == z) {
   println("20 is equal to 20")
} else {
   println("20 is ten away from 30")
}
```
* The first If Statement is checked.  It won't execute because 20 is not greater than 30.
* The second If condition is checked.  It will execute because 20 = 10+10.  
* The else statement is ignored because an If condition was met

```scala
if (x < y) {
    if (str1 == "Game Over!") {
        var z = str1.toUpperCase()
        print(z + " 20 is less than 30")
} else if (x == y) {
        println("It's not")
} else {
        println("20 is not greater than 30")
}
```
* The first If condition is checked.  20 is less than 30.
* Since ```str1``` IS EQUAL to ```Game Over!``` it will execute statements.
* ```else if``` and ```else``` conditions are ignored because a Condition has been met.