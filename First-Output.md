[WORK IN PROGRESS]
***
There are three ways to output data to the console.  This is ```print```, ```println``` and ```printf```.
***
# Synatx
```
print("Text goes here");
```
```
println("Text goes here");
```
```
printf("Text goes here");
```
## println
```println()``` allows you to output data to the console that prints a new line after every statement.

```scala
/*
Game
Over
*/
println("Game");
println("Over");
```

## print
```print()``` however won't print to a new line after every statement.

```scala
// GameOver
print("Game");
print("Over");

print(2+3);    // 5
```

## printf
* You can not print an integer with ```printf```