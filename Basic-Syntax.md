[WORK IN PROGRESS]
***

***

# First Program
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