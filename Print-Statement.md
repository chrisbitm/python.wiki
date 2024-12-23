A Print Statement is a command that displays any data as Output to the Console. It can be used for debugging and used to provide feedback or any results to the user.

# print()
The ```print``` statement will display text in the console keeping the carriage return in place.  <br><br>
[Input]
```scala
print("Game");  
print("Over");
``` 
[Output]:
```
GameOver
```
* Notice how there is no space after Game in the first statement.

# println()
The ```println``` statement will display text in the console and will break-to a New Line after the statement has been executed.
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