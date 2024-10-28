***
There are two ways to store arguments.  These are either immutable and mutable expressions.
***

There are two ways to store arguments.
```scala
val x: Byte = 2+2;
var y: Short = 32768 - 1;
```
OR
```scala
val x: Byte = 4;
var y: Short = 32767;
```

* The argument stored in ```val x```  is considered immutable.  This means what is stored in ```x``` cannot be changed.  This is also know as a Constant.
* The argument stored in ```var y``` is considered mutable.  This means what is stored in ```y``` can be changed at any time.

It is generally a good idea to have your immutable values to be in all caps to show that it will remain the same, but this isn't necessary.  It is just good practice.