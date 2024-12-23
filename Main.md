Every Scala program must have a ```main``` Function.  Otherwise, an error will be raised, and the compile will fail.  The ```main``` Function is an entry point for a Scala program.

# ```main``` Function
```scala
def main(args: Array[String]): Unit = {
  print("Game Over);
}
```
* ```def``` is a Keyword that defines a Function.
* ```main``` is the name of the Function.
* ```(args: Array[String]):``` is a parameter that represents the command-line arguments passed to the program.  This Parameter is also needed in order for any Scala program to be compiled.
* ```Unit =``` is a Return Type that tells the program that the Function does not Return any Statements.
* ```{ print("Game Over); }``` prints ```Game Over``` in the Console per the above example, but any code that you want can go between the Curly Brackets.