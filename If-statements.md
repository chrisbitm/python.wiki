***
If statements are Boolean expressions that execute code if parsed condition(s) evaluate to either ```true``` or ```false```.  You can also have an If statement that only evaluates to ```true``` as well.  Many conditions can be passed to an If statement.  You can also have nested If Statements.  If expressions can pass anything including Strings and Values.
***
# Syntax
## if condition (Basic Form)
```
if (condition) {
   statements
}
```
* The statements will execute if the expression (condition) is true.
## if-else
```
if (condition) {
   statement if true 
} else {
   statement if false
}
```
* If the condition is true, the statements in the first sub-routine will execute.  Otherwise, statements will execute if the expression (condition) is false.
## else if - else
```
if (condition) {
   statement if true 
} else if (condition) {
   other statement if true
} else {
   statement if false
}
```
* If the condition is true, the statements in the first sub-routine will execute.  If it isn't true, then it will proceed with the ```else if``` condition and execute those statements in that sub-routine happens to be true.  Otherwise, the statements in ```else``` will execute if the expression (condition) is false.
## Nested If
```
if (condition) {
    if (condition) {
        statement if true
    } else if (other condition) {
        statement if true
    } else {
        statement if false
    }
}
```
* If the condition is true, the statements in the first sub-routine will execute.  If it is, then it will proceed with the nested ```if``` within, in turn executing the statements if they happen to be true.  If it isn't true, then it will proceed with the ```else if``` condition and execute the statements in that sub-routine if that happens to be true.  Otherwise, the statements in ```else``` will execute if the expression (condition) is false.

# Examples
```scala
val x: Byte = 20;
val y: Byte = 30;
val z: Byte = 10+10
val str1: String = "Game Over";
```
```scala
// 20 is less than 30 //
if (x < y) {
   println("20 is less than 30");
}
```
* In this example, the statement will execute because 20 is less than 30.
```scala
// 20 is less than 30 //
if (x < y) {
   println("20 is less than 30"); 
} else {
   println("20 is greater than 30");
}
```
* In this example, the statement will execute because 20 is less than 30.
* The else statement is ignored since 20 is not greater than 30.

Consider that you changed the conditions a little bit:  Consider below.
```scala
// 20 is equal to 20//
if (x > y) {
   println("20 is greater than 30") 
} else if (x == z) {
   println("20 is equal to 20")
} else {
   println("20 is ten away from 30")
}
```
* The first If condition is checked.  It won't execute the expressions because 20 is not greater than 30.
* The second If condition is checked.  It will execute because ```x = 20``` is equal to ```z=10+10```  
* The else statement is ignored, despite how true the expression says.

The nested If Block below is better expressed with the expression ```str1``` that holds the argument ```Hello World```.
```scala
// GAME OVER 20 is less than 30 //
if (x < y) {
    if (str1 == "Game Over") {
        var z = str1.toUpperCase()
        print(z + " 20 is less than 30")
} else if (x == y) {
        println("It's not")
} else {
        println("20 is not greater than 30")
}
```
* The first If condition is checked.  20 is less than 30.
* Since it is true it enters into the nested If condition and checks to see if it is true.  Since ```str1``` IS EQUAL to ```Game Over``` it will execute statements.
***
Esentially, If blocks are only ran once, and once it finds a True condition, everything else is ignored.  So, when utilizing If statements, carefully plan out your code
***
