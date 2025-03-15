
In Scala, the main function serves as the entry point of a program.  When you execute a Scala application, the runtime looks for this Function to begin execution.  This snippet of Code is the bare essentials needed to run any project.

```scala
def main(args: Array[String]): Unit = {
  print("Game Over);
}
```
* `def` is a Keyword that defines a Function.
* `main` is the name of the Function.  However, if the Project only has one Function, it must be called `main`
* `(args: Array[String])` is a parameter that represents the command-line arguments passed to the program. This parameter is necessary for any Scala program to compile and run.
* `Unit` is the return type that indicates the function doesn't return any value.  It must have this Return Type.
* `{ print("Game Over") }` is the function body. It prints "Game Over" to the console, but you can include any code you want between the curly braces.

If there is only one Function, it _**MUST**_ be called `main`.  This is because the Scala Environment accepts a certain Signature.  This Signature must have 3 things:
* A Function called `main`.
* A `Unit` Return Type.
* The parameter `args: Array[String]`

The Interpreter looks for a Function called Main.  You can't just name the Entry Point however you want.

The `args: Array[String]` parameter signals the runtime where the program’s entry point is.  While the parameter is required for recognition, it also allows you to pass inputs to the program at runtime, such as file names or configuration options.  This is beyond the scope of this page, but it is explained in greater detail somewhere else.

Since the Entry Point of the Program accepts other Functions and Methods.  It doesn't need to Return anything.  This is why `Unit` is expected.  It doesn't have to Return anything at all.

This is what the error looks like if you don't follow the Convention along with its Strict expectations.<br />
![image](https://github.com/user-attachments/assets/8753a0da-0a12-4a34-aca6-a8558f8f134f)

