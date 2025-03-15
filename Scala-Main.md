***
In Scala, the main function serves as the entry point of a program, similar to other languages like Java. When you execute a Scala application, the runtime looks for this Function to begin execution.  This snippet of Code is the bare essentials needed to run any project.
***
```scala
def main(args: Array[String]): Unit = {
  print("Game Over);
}
```
* `def` is a Keyword that defines a Function.
* `main` is the name of the Function.  However, if the Project only has one Function, it **must**
 be called `main`
* `(args: Array[String])` is a parameter that represents the command-line arguments passed to the program. This parameter is necessary for any Scala program to compile and run.
* `Unit` is the return type that indicates the function doesn't return any value.
* `{ print("Game Over") }` is the function body. It prints "Game Over" to the console, but you can include any code you want between the curly braces.


Every Scala program must have a `main` Function.   Otherwise, you will receive this error after the Project is Compiled<br />
![image](https://github.com/user-attachments/assets/8753a0da-0a12-4a34-aca6-a8558f8f134f)

