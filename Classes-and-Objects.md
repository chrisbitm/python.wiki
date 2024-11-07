An Object acts as a single instance.  An Object is an instance of a Class. When a Class is defined, no memory is allocated until an object of that class is created.  
# Objects
```
object greet {
    def main(args: Array[String]): Unit = {
        var greeting = "Good Morning"
        var g1 = new Intro(greeting)
        println( g1.toGreet() )
    }
}
```



```scala
class Intro(var greeting: String) {
    def toGreet(): String = {
        return greeting;
    }
}
object greet {
    def main(args: Array[String]): Unit = {
        var greeting = "Good Morning"
        var g1 = new Intro(greeting)
        println( g1.toGreet() )
    }
}
```
```
Good Morning
```
* ```class Intro``` defines the Class name.  The name can be whatever you want, but it has to start with a Capital Letter.
* ```var greeting: String``` is the initial parameter whenever a new Object is created.  This means that whenever a new Object is created, it takes that parameter when it initializes.  You have to declare either ```var``` or ```val``` when defining initialization parameters.
* ```def toGreet``` is a function that has a String Return Type and returns ```greeting```.
* ```object greet``` is a single instance of a class.  The Main Method along with any Functions to pass will go in here.

