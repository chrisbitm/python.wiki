A Return statement is used to exit a function and optionally pass a value back to the caller. When the Return statement is executed, the function stops its execution, and control is transferred back to the point where the function was called.  A Return Statement is also used to end the execution of a Function.

There are two ways to write out a Return Statement when writing Functions.  Below are two examples that perform the very exact thing.

### Explicit
``` scala
def add(): Byte = {
    return 3 + 4
}

def main(args: Array[String]): Unit = {
    val result = add();
}
```
* ```return 3 + 4``` immediately ends the execution of the Function and Returns the value of ```7```.
* The Function `add` is called and its Value of `7` is stored in Variable `result`.

### Implicit
``` scala
def add(): Byte = {
    3 + 4
}

def main(args: Array[String]): Unit = {
    val result = add();
}
```
* `3+4` is the last Expression in the Function Block.
* The value is stored into result 
The reason as to why you don't have to explicitly have a Return Statement in your code is because the last expression in a Function is always going to be returned.

Regardless, it is good practice to use the Explicit Method.  It shows that the Function ends execution at the appropriate moment. 