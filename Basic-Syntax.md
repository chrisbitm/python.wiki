# First Program
``` Scala
object NoStart {
  def main(args: Array[String]) = {
    println("Game Over")
  }
}
```
* **_``object NoStart { }``_** Defines the object with the name _**No Start**_.  This can be called whatever your like.  Objects act as a single instance of a Class.

* **_``def main(args: Array[String]) = { }``_** Within the _**No Start**_ object, the main method is invoked.  This is the main entry-point for any program (Script).  It takes an Array, or arbitrary number, of ```args``` of declared elements ``Strings`` as Input.  If you are familiar with the programming language Java, this is like using the ``static`` method.

* **_``println``_** This code will print the words _Game Over_ to the screen.

An alternative solution to this would be to use the ```print()``` function.
``` Scala
object NoStart {
  def main (args: Array[String]) = {
    print("Game ");
    print("Over");
  }
}
```
* Notice the space on the first line ```print("Game ")```.
* Both codes above will produce the same output.

# Comments
Comments are code that isn't compiled (Or read) when executed.  There are two ways to do this:
```scala
// This is a comment
```

```scala
/* These are
lines of
comments
*/
```

Anything in between ```/* */``` will not execute and can be used as to execute a line of code without going through several routines in a program.
```scala
/*
object NoStart {
  def main(args: Array[String]) = {
    println("Game Over")
  }
}
*/

// This 
object GameStart {
  def main(args: Array[String]) = {
    println("Game Start")
  }
}
```
Comments are also great to label code for not only you but others as well.  Sometimes, people forget what the intention of a block of code does.