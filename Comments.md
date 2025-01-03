Comments are code that isn't read when executed.  .There are two ways to do this:

```scala
// This is a comment
```

```scala
/*
 * These are
 * lines of
 * comments.
 * -----------
 * blah blah
 * blah bah blah.
 * blah
 */
```

Anything in between ```/*``` and ```*/``` will not execute and can be used as to debug a certain area of a script.  Consider below.
```scala
/* // This does not run
object NoStart {
  def main(args: Array[String]) = {
    println("Game Over")
  }
}
*/

// This does
object GameStart {
  def main(args: Array[String]) = {
    println("Game Start")
  }
}
```
