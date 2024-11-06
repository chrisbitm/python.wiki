Methods and Functions are interchangeable terms, but there is a slight difference between the two terms.  A Function is a block of code that can perform a task while accepting parameters returning a specific result.  Likewise, a Method is a block of code that performs that same task, but its scope is defined within the Class or Object it is associated with.  

# Syntax
## As a Function
```
def functionName( [List of parameters]) : [return type] = {
    statements go here...
    return [statement]
}
```
## As a Method
```
object Objectname {
    def functionName( [List of parameters] ) : [return type] = {
        statements go here...
        return [statement]
    }
}
```

# Main Class
```scala
def main(args: Array[String]): Unit = {
  println("Game Over");
}
```
* The Function above declares the Main Function (Or Main Class as Scala calls it).  As it currently presents, it will output the words, Game Over, to the console.  All other code must go inside this Main Function.  If you are in an IDE or a text editor, all code must go inside this Function.

* ```def``` is a keyword used in order to define a function in Scala
* ```functionName``` is the name of the function.
* ```list of parameters``` is whatever arguments that you want the program to pass.
*```return type``` and ```return [statement]``` is telling the program what Datatype to pass when the block of code ends.  The return type and return statement must be of the same Datatype or else an error is raised. 

# Returns
## Return Type
A Return Type defines and constrains the Data type of the value to be returned.  This can be any Data Type.  If a Function is defined that has no need to return anything, use ```Unit``` as in the Main Class example above.

## Return [Statement]
A Return Statement is a statement to be parsed when its Function is called.

## Default Parameters
```scala
def main(args: Array[String]): Unit = {
    bar() // 69
}
def bar(a: Byte = 69): Unit = {
    println(a)
} 
* ```bar``` Function has Parameter ```a: Byte = 69``` with a print statement to display ```a```.  The Function call ```bar()``` inside Main Function does not need an argument passed because one is declared. 

However, if you add a parameter to be called from ```foo``` inside Main, its argument will be overwritten.
```scala
def main(args: Array[String]): Unit = {
    bar(105) // 105
}
def bar(a: Byte = 69): Unit = {
    println(a)
}
```

If you append the parameter ```b: Byte``` you will get an error.
```scala
def main(args: Array[String]): Unit = {
    bar(105) // 105
}
def bar(a: Byte = 69, b: Byte): Unit = {
    println(a)
}
```
* Placing ```b: Byte``` as the first Parameter produces no error

You will get the desired result if you add ```println(b)``` statement to Function ```bar```.
```scala
def main(args: Array[String]): Unit = {
    bar(105)
}
def bar(b: Byte, a: Byte = 69): Unit = {
    println(a)
    println(b)
}
```
* As you noticed, parameters don't have to have any arguments. Default arguments passed to the parameters, however, need to be on the right most side.  The code below will raise an error if the parameters of ```foo``` are reversed.
```scala
def main(args: Array[String]): Unit = {
    bar(105)
}
def bar(a: Byte = 69, b: Byte): Unit = {
    println(a)
    println(b)
}
```