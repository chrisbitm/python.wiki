In C#, assignment operators are used to assign values to variables. The most common is the simple = operator, but there are also compound assignment operators that combine arithmetic or bitwise operations with assignment.

## Equal
```C#
int x = 5;
```

## Add and Assign
```C#
// Variables
int x = 5;

// Add to the value of 'x'
x += 3

// Write new value of 'x' to Console
Console.WriteLine(x)
```

## Subtract and Assign
```C#
// Variables
int x = 5;
x -= 3

// Write new value of 'x' to Console
Console.WriteLine(x)
```

## Multiply and Assign
```C#
// Variables
int x = 5;
x *= 3

// Write new value of 'x' to Console
Console.WriteLine(x)
```

## Divide and Assign
```C#
// Variables
int x = 5;
x /= 3

// Write new value of 'x' to Console
Console.WriteLine(x)
```

## Modulus and Assign
```C#
// Variables
int x = 5;
x %= 3

// Write new value of 'x' to Console
Console.WriteLine(x)
```

## Bitwise AND and assign
```C#
// Variables
int x = 5;  // Binary: 0101
int y = 4;  // Binary: 0100

/*
 Comparing Bitwise
 0101 AND 0100 = 0100 
*/
x &= y

// Write new value of 'x' to Console
Console.WriteLine(x)
```

## Bitwise OR and assign
```C#
// Variables
int x = 5;  // Binary: 0101
int y = 4;  // Binary: 0100

/*
 Comparing Bitwise
 0101 OR 0100 = 0101 
*/
x &= y

// Write current value of 'x' to Console
Console.WriteLine(x)
```

## Bitwise XOR (Exclusive OR) and assign
```C#
// Variables
int x = 5;  // Binary: 0101
int y = 4;  // Binary: 0100

/*
 Comparing 5 and 4
 or 0101 XOR 0100 = 0001 
*/
x &= y

// Write 'x &= y' to Console
Console.WriteLine(x)
```

## Bitwise << (Left Shift) and assign
```C#
// Variables
int x = 5;  // Binary: 0101
int y = 4;  // Binary: 0100

/*
 Shifting 0101 by 'y' bits 
*/
x <<= y

// Write new value 'x' to Console
Console.WriteLine(x)  // 01010000 = 80 
```

## Bitwise >> (Right Shift) and assign
```C#
// Variables
int x = 5;  // Binary: 0101
int y = 4;  // Binary: 0100


// Shifting 0101 by 'y' bits
x >>= y

// Write new value 'x' to Console
Console.WriteLine(x)  // 00000000000 = 5 
```