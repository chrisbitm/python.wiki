# Default Parameters vs Positional Parameters
## Default
```scala
def main(args: Array[String]): Unit = {
    bar()
}
def bar(a: Byte = 69): Unit = {
    println(a)
} 
```
* ```bar``` Mehtod has Parameter ```a: Byte = 69```.  The Function Call ```bar()``` inside Main Function does not need an argument passed because the only Parameter ```a = 69``` is assumed. 

```scala
def main(args: Array[String]): Unit = {
    bar(105)
}
def bar(a: Byte = 69): Unit = {
    println(a)
}
```
* This will give you 105.  This is because the default parameter assigned to ```a``` is overwritten.

## Positional
However, if you append the Parameter ```b: Byte``` to Method ```bar``` you will raise an error.  This is because any Default Parameters set must be to the left of the other Parameters. 
```scala
def main(args: Array[String]): Unit = {
    bar(105)
}

def bar(a: Byte = 69, b: Byte): Unit = {
    println(a)
}
```

But if you append it as the first Parameter, the error will cease.  But it won't print 105 that is inside the Main Method.
```scala
def main(args: Array[String]): Unit = {
    bar(105)
}

def bar(a: Byte = 69, b: Byte): Unit = {
    println(a)
}
```

```scala
def main(args: Array[String]): Unit = {
    bar(105)

def bar(b: Byte, a: Byte = 69): Unit = {
    println(a)
    println(b)
}
```
* A simple print statement in the bar Method will display both values.  That is because the value of ```b``` is now considered 105.

Default Parameters must be set to the right.  the below example will raise an error.

```
def main(args: Array[String]): Unit = {
    bar(105,12)
}
def bar(b: Byte, c: Byte = 24, d:Byte, a: Byte = 69): Unit = {
    println(a)
    println(b)
    println(c)
    println(d)

} 
```
But the below fixes the problem.
```
def main(args: Array[String]): Unit = {
    bar(105,12)
}
def bar(b: Byte, d: Byte, c: Byte = 24, a: Byte = 69): Unit = {
    println(a)
    println(b)
    println(c)
    println(d)

} 
```
Here is what the above is doing.  Consider the placement of the various Parameters in the bar Method compared to what is being called to foo in the Main Method.
* ```println(a)``` will output 69 since it is the default argument set for Parameter ```a```.
* ```println(b)``` will output 105 since it is the first argument in its call to foo.
* ```println(c)``` will output 24 since it is the default argument set for Parameter ```c```.
* ```println(d)``` will output 12 since it is the second argument in its call to foo.