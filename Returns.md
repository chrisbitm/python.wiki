A Return statement is used to exit a function and optionally pass a value back to the caller. When the Return statement is executed, the function stops its execution, and control is transferred back to the point where the function was called.  A Return Statement is also used to end the execution of a Function.

``` scala
def add(): Byte = {
    return 3 + 4
}

def main(args: Array[String]): Unit = {
    val result = add();
    print(result)
}
```
* ```return 3 + 4``` immediately ends the execution of the Function and Returns the value of ```7```.
* stores it to the Immutable value ```result```.

There are two ways 

### Expicit