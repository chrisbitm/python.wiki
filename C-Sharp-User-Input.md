In C#, you can get user input using `Console.ReadLine()`

## String
```C#
Console.Write("What is your Name?  ");
string firstname = Console.ReadLine();
Console.WriteLine("Hello, " + firstname);
```

## Integer
For the Compiler to accept a Numeral as Input, wrap `Console.ReadLine() with the `Convert.To()` Method 
```C#
Console.WriteLine("What is your Age?  ");
int age = Convert.ToInt32(Console.ReadLine());
Console.WriteLine("Your age is " + age);
```
```C#
Console.WriteLine("What is pi?  ");
double pi = Convert.ToDouble(Console.ReadLine());
Console.WriteLine("Pi is " + pi);
```

The `Convert.To()` Method will work with any Data Type as well.