[WORK IN PROGRESS]
***
There are three ways to output data to the console.  This is ```print```, ```println``` and ```printf```.  Each has its uses.
***

# print()
The ```print``` statement will display text in the console keeping the carriage return in place.
```scala
/*
**     Game Over5
*/
print("Game ");  
print("Over");
print(2+3)
``` 
* Notice how there is a space after Game in the first statement and not space in between the number 5 and 'r' in the word Over.

# println()
The ```println``` statement will display a line of text in the console and will break-to a New Line after the statement has been executed.
```scala
/*
**     Game Over
**     5 
*/
println("Game Over");

print(2+3);    // 5
```

```scala
/*
**     Game
**     Over
*/
println("Game");
println("Over");
```

# printf()