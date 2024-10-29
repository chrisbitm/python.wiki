[WORK IN PROGRESS]

***
This Page describes how you can get Scala to accept input from the User.  The thing about this is that Scala will interpret this as a String of text regardless of what you type.  It's Datatype must be a String or else you will get an error.
***

# Methods
## Import
```scala
import scala.io.StdIn._
```
```scala
import scala.io.StdIn.readLine
```
* Module imports are at the very top of the file.

## Argument Declaration

```scala
import scala.io.StdIn._  // OR scala.io.StdIn.readLine
val x = readLine("Enter your Name:  ");
val y = readLine("Enter a Number:  ");
```

# Example (Both methods)
* Assume your input for ```x``` is Yoda and ```y``` is 900.
```scala
import scala.io.StdIn.readLine;

object Main {
  def main(args: Array[String]): Unit = {
    var x: String = readLine("Enter your Name:  ")
    var y: String = readLine("Enter a number:  ")
    var age = y.toInt;
    print("H 
  }
}
```
```scala
object Main {
  def main(args: Array[String]): Unit = {
    var x: String = scala.io.readLine("Enter your Name:  ")
    var y: String = scala.io.redLine("Enter a number:  ")

```scala
object Main {
  def main(args: Array[String]): Unit = {
    var p: String = scala.io.StdIn.readLine("Enter a number:  ")
    print(p)
  }
}
```
* The input method is easier since it makes the code look nicer when looking at the script as a whole.  Also, since ```readLine``` *is only able to accept a String, it is ok to declare it implicitly.  However, since consistency is often a good practice, choose whatever method you want and stick with it.
