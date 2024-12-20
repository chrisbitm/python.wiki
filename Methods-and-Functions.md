You may hear Methods and Functions being interchangeable terms, but there is a slight difference between them.

A Function is defined as a block of code that performs a computation.  It can take inputs, known as Arguments or Parameters; and can return a result as Output depending on its Use Case.  Functions encourage organization of code, for ease of readability as well as efficiency. 

Likewise, a Method is a Function that is associated with an Object or a Class. However, it only defines behavior that can be executed on that Object or Class.

# Syntax
## As a Function
```
def functionName(parameters): [Return type] = {
    statements go here...
    return [statement]
}
```
* ```def``` is a keyword the defines a Function.
* ```functionName``` is the name of the function.
* ```(parameters):``` is whatever arguments that you want to pass.
* ```Return type``` and ```return [statement]``` is telling the program what to return.  The ```return [statement]``` must be of the same Datatype as the Return type or else an error is raised. 

## As a Method
```
object ObjectName {
    def functionName(parameters) : [return type] = {
        statements go here...
        return [statement]
    }
}
```

# Example
```scala
def (args: Array[String]): Unit = {
  println("Game Over");
}
```
* The code above declares a Function named main.  As it currently presents, it will output the words, Game Over, to the console.  If you are in an IDE or any Text Editor (eg: Notepad), you must put code inside some Function.  ```Unit``` is special and does not need a Return Statement at all.

## Returns
### Return Type
A Return Type defines and constrains the Data type of the value to be returned.  This can be any Data Type.

### Return [Statement]
A Return Statement is a statement to be returned when its Function is called.  For example, if a String is a Function's Return Type, its Return Statement must be set to String.  Likewise, if the Return type is an Int, its Return Statement must be of Int Datatype.
* If a Function has no need to return anything, use ```Unit``` as in the Main Class example above.