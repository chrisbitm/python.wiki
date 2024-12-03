You may hear Methods and Functions being interchangeable terms, but there is a slight difference between them.  A Function is a block of code that can perform a task while accepting parameters returning a specific result.  Likewise, a Method is a block of code that performs that same task, but its scope is defined within the Class or Object it is associated with.

# Syntax
## As a Function
```
def functionName( [List of parameters] ): [Return type] = {
    statements go here...
    return [statement]
}
```
* ```def``` is a keyword used in order to define a Function.
* ```functionName``` is the name of the function.
* ```( [List of parameters] ):``` is whatever arguments that you want the program to pass inside ().  Do not forget the Colon, or else an error will be raised.
* ```Return type``` and ```return [statement]``` is telling the program what to return.  The ```return [statement]``` must be of the same Datatype as the Return type or else an error is raised. 

## As a Method
```
object ObjectName {
    def functionName( [List of parameters] ) : [return type] = {
        statements go here...
        return [statement]
    }
}
```
* As you can see, the syntax has not changed.  Its scope is now within the Object named ```objectName```.

# Main Class
```scala
def main(args: Array[String]): Unit = {
  println("Game Over");
}
```
* The code above declares a Function named main.  As it currently presents, it will output the words, Game Over, to the console.  If you are in an IDE or any Text Editor (eg: Notepad), you must put code inside some Function.  ```Unit``` is special and does not need a Return Statement at all.

## Returns
### Return Type
A Return Type defines and constrains the Data type of the value to be returned.  This can be any Data Type.

### Return [Statement]
A Return Statement is a statement to be returned when its Function is called.  If a String is to be returned at the end of a Function Block, its Return Type must be set to String.  Likewise, if the Return type is an Int, the Return Statement must be of Int Datatype.
* If a Function has no need to return anything, use ```Unit``` as in the Main Class example above.

# Default Parameters vs Positional Parameters
## Default
```scala
def main(args: Array[String]): Unit = {
    bar()
}
def bar(a: Byte = 69): Unit = {
    println(a)
} 
```
* ```bar``` Mehtod has Parameter ```a: Byte = 69```.  The Function Call ```bar()``` inside Main Function does not need an argument passed because the only Parameter ```a = 69``` is assumed. 

```scala
def main(args: Array[String]): Unit = {
    bar(105)
}
def bar(a: Byte = 69): Unit = {
    println(a)
}
```
* This will give you 105.  This is because the default parameter assigned to ```a``` is overwritten.

## Positional
However, if you append the Parameter ```b: Byte``` to Method ```bar``` you will raise an error.  This is because any Default Parameters set must be to the left of the other Parameters. 
```scala
def main(args: Array[String]): Unit = {
    bar(105)
}

def bar(a: Byte = 69, b: Byte): Unit = {
    println(a)
}
```

But if you append it as the first Parameter, the error will cease.  But it won't print 105 that is inside the Main Method.
```scala
def main(args: Array[String]): Unit = {
    bar(105)
}

def bar(a: Byte = 69, b: Byte): Unit = {
    println(a)
}
```

```scala
def main(args: Array[String]): Unit = {
    bar(105)

def bar(b: Byte, a: Byte = 69): Unit = {
    println(a)
    println(b)
}
```
* A simple print statement in the bar Method will display both values.  That is because the value of ```b``` is now considered 105.

Default Parameters must be set to the right.  the below example will raise an error.

```
def main(args: Array[String]): Unit = {
    bar(105,12)
}
def bar(b: Byte, c: Byte = 24, d:Byte, a: Byte = 69): Unit = {
    println(a)
    println(b)
    println(c)
    println(d)

} 
```
But the below fixes the problem.
```
def main(args: Array[String]): Unit = {
    bar(105,12)
}
def bar(b: Byte, d: Byte, c: Byte = 24, a: Byte = 69): Unit = {
    println(a)
    println(b)
    println(c)
    println(d)

} 
```
Here is what the above is doing.  Consider the placement of the various Parameters in the bar Method compared to what is being called to foo in the Main Method.
* ```println(a)``` will output 69 since it is the default argument set for Parameter ```a```.
* ```println(b)``` will output 105 since it is the first argument in its call to foo.
* ```println(c)``` will output 24 since it is the default argument set for Parameter ```c```.
* ```println(d)``` will output 12 since it is the second argument in its call to foo.