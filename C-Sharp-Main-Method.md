In C#, the Main method is the entry point of a C# console application or Windows application. It's where the program starts execution. Every C# application must have one (and only one) Main method defined.

```C#
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Telletubbies");
    }
}
```
* In C# Programming Language, the parameters `string[] args` can be omitted and not necessary for a program to run.

Below are acceptable `Main` Methods 
static void Main()
static void Main(string[] args)
static int Main()
static int Main(string[] args)             // With arguments and exit code
