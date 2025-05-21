In C#, a Constant is a Variable whose value is set and cannot be changed afterward.
```C#
const double Pi = 3.14159;
const int MaxUsers = 100;
```

You can't use the `const` keyword to declare an unknown value.

**WILL NOT WORK**
```C#
const int product_id;
```

**WILL WORK**
```C#
const int product_id = 2810;
```

