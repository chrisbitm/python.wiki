# Variables

Consider the syntax below:

```scala
val x;
var y;
```
* ```val x``` is considered mutable.  This means that the value of 'x' can not be changed and will remain the same.
* ```var y``` is considered immutable.  This means that the value of 'y' can be changed at any time the programmer sees fit.


## Data-Types
In Scala, there are two Data types; primitive and non-primitive.  Generally, 

## Primitive
```scala
val b: Byte = 1
val i: Int = 1
val l: Long = 1
val s: Short = 1
val d: Double = 2.0
val f: Float = 3.0
```
### Non-primitive
```scala
object Hello {
  def main (args: Array[String]) = {
    var EndGame: String = "Game Over"
    println(EndGame)
  }
}
```
String: Represents a sequence of characters, such as "Hello, World!".

Arrays: A collection of elements, either primitive data types or objects, depending on how they are declared.

Class: A blueprint from which individual objects are created. Each class can contain fields and methods to describe the behavior of an object.

Interface: A reference type in Java that is a collection of abstract methods. A class implements an interface, thereby inheriting the abstract methods of the interface.