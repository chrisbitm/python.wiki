***
There are two ways to store arguments.  These are either immutable or mutable expressions.  These are declared with a ```val``` and ```var```.  Both has its use-cases.
***

```scala
val x: Byte = 2+2;
var y: Short = 32768 - 1;
```
```scala
val x: Byte = 4;
var y: Short = 32767;
```

* The argument stored in ```x``` is considered immutable.  This means that ```x``` cannot be changed.
* The argument stored in ```y``` is considered mutable.  This means that ```y``` can be changed at any time.

It is generally a good idea to have your immutable values to be in all caps to show that it will remain the same, but this isn't necessary.  It is just good practice.