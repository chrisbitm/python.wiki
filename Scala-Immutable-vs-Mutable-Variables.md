There are two ways to store arguments.  These are either immutable or mutable expressions.  These are declared with ```val``` and ```var```.

`val` means an Immutable Variable while `var` means a Mutable Variable


```scala
val x: Byte = 2+2;
var y: Short = 32768 - 1;
```
```scala
val x: Byte = 4;
var y: Short = 32767;
val z = x - y
print(z)
```
* The argument stored in ```x``` and ```z``` is considered immutable.  This means that ```x``` cannot be changed.
* The argument stored in ```y``` is considered mutable.  This means that ```y``` can be changed at any time.