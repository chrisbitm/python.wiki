Positional Arguments (Or Parameters) refer to the method of passing Arguments to a Function.  Each Argument is matched to a corresponding Parameter in the order they appear in your code.

### Method 1
``` scala
def add(a: Byte, b: Byte): Byte = {
    return (a + b).toByte
}

def main(args: Array[String]): Unit = {
    val result: Byte = add(3, 4);
    print(result)
}
```
* The ```add``` Function requires Parameters before being called into ```main```. 
* The ```add``` Function 
### Method 2
``` scala
def add(a: Byte, b: Byte): Byte = {
    return (a + b).toByte
}

def main(args: Array[String]): Unit = {
    val result: Byte = add(a = 3,b = 4);
    print(result)
}
```