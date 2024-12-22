A Function Call is the process of invoking or executing a defined function within another Function.

# Example
``` scala
def helloWorld(): String = {
    return "Hello World";
}

def main(args: Array[String]): Unit = {
  var greet = helloWorld();
  print(greet)
}
```