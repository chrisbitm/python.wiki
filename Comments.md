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

Anything in between ```/* */``` will not execute and can be used as to debug a cetain area of your script.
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