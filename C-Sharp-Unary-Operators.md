## Increment / Decrement
The placement of the symbols determines the behavior of when the Count occurs.

`++x` is Pre-Increment, meaning that it will add a count **BEFORE** returning a new value.

`x++` is Post-Increment, meaning that it will add a count **AFTER** returning a new value.
Same goes for `x--` and `--x`
```C#
int x = 5;
int y = ++x;  // y = 6, x = 6
int z = x--;  // z = 6, x = 5

Console.WriteLine(x);
Console.WriteLine(y);
Console.WriteLine(z);
```


## Bitwise Compliment ~
The bitwise complement operator `~` inverts each bit of an integer.

It flips all bits: 1s become 0s, and 0s become 1s.

It works on integral types like int, uint, long, ulong, short, byte, etc.

```C#
int x = 5;       // Binary: 00000000 00000000 00000000 00000101
int y = ~x;      // Binary: 11111111 11111111 11111111 11111010

Console.WriteLine(y);  // Output: -6
```
