A Function is defined as a block of code that performs a computation.  It can take inputs, known as Arguments or Parameters (Depending on who you talk to.  Functions encourage organization of code, for ease of readability as well as efficiency.

Every Scala program must have ```main``` Function in order for Scala to compile.  Otherwise, you will raise an error.

# Example
```scala
def main(args: Array[String]): Unit = {
  println("Game Over");
}
```
> If you are in an IDE or any Text Editor (VS Code, Notepad, et cetera), you must put code inside some Function.

## Returns
### Return Type
A Return Type defines and constrains the Data type of the value to be returned.  This can be any Data Type.

### Return [Statement]
A Return Statement is a statement to be returned when its Function is called.  For example, if a String is a Function's Return Type, its Return Statement must be set to String.  Likewise, if the Return type is an Int, its Return Statement must be of Int Datatype.
* If a Function has no need to return anything, use ```Unit``` as in the Main Class example above.