Methods and Functions are interchangeable terms, but there is a slight difference between the two terms.  Methods are Functions within a Class and Functions act outside of its scope.  Despite that, you may hear somebody refer to them simply as Functions, leading to possible confusion.

# Syntax
## As a Function
```
def functionName( [List of parameters] ) : [return type] = {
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
* ```def``` is a keyword used in order to define a function in Scala
* ```functionName``` is replaced by the name of the function.  This can be whatever you want.  There are limitations that you should consider in naming convention.  They can't start with a capital letter, can't start with a number, and can't start with an underscore.
* ```list of parameters``` is replaced by whatever arguments that you want the program to pass.
*```return type``` and ```return [statement]``` is telling the program what Datatype to pass when the function ends.  In other words, if the return type is a ```String``` than the `return statement``` must be either a String of text or a String stored in a variable.

## Returns
### Return Type
A Return Type defines and constrains the Data type of the value to be returned when called from a subroutine.  This can be any Data Type.  Use the ```Unit``` Return Type iff a Method/Function doesn't require one.
### Return Statement
A Return Statement ends the execution of a Method/Function. 

## Default Parameters
In the example below, the Function ```bar``` returns the argument of 69 passed by the parameter ```a: Byte = 69```.  The called Function inside ```main``` does not need an argument passed because a default is set within the Function ```bar```. 
```scala
def main(args: Array[String]): Unit = {
    bar() // 69
}
def bar(a: Byte = 69): Unit = {
    println(a)
} 
```
However, if you add a parameter to foo inside the ```main``` Method, its argument will be overwritten.
```scala
def main(args: Array[String]): Unit = {
    bar(105) // 105
}
def bar(a: Byte = 69): Unit = {
    println(a)
}
```
If you add the parameter ```b: Byte``` it will produce an error. 
```scala
def main(args: Array[String]): Unit = {
    bar(105) // 105
}
def bar(b: Byte, a: Byte = 69): Unit = {
    println(a)
}
```
But this works if you add ```println(b)``` to the Function ```bar```.
```scala
def main(args: Array[String]): Unit = {
    bar(105)
}
def bar(b: Byte, a: Byte = 69): Unit = {
    println(a)
    println(b)
}
```
As you noticed, parameters don't have to have any arguments. Default arguments passed to the parameters, however, need to be on the right most side.  The code below will raise an error if the parameters of ```foo``` are reversed.
```scala
def main(args: Array[String]): Unit = {
    bar(105)
}
def bar(a: Byte = 69, b: Byte): Unit = {
    println(a)
    println(b)
}
```