# Basic Syntax

## First Program
``` Scala
object NoStart {
  def main(args: Array[String]): Unit = {
    println("Game Over")
  }
}
```
* **_``object NoStart { }``_**: Defines the object with the name _**No Start**_.  This can be called whatever your like.  Objects are instances of a Class.

* **_``def main(args: Array[String]): Unit { }``_**: Within the _**No Start**_ object, the main method in invoked.  This is the main entry-point for any program (Script).  It takes an array, or arbitrary number, of ```args``` of declared elements as Input.  ```Unit``` is similar to ```void``` in Java among other languages.

* **_``println``_**: This is similar to ```print ()``` in Python.  The above code will print the words _"Game Over"_ to the user.

### Be Careful
```println ()``` and ```print ()``` are separate commands that produce different results.  One creates a line-break and the ladder doesn't.