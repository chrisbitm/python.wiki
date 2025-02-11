A Variable can have a short name or a more descriptive name.  There are rules that Python must follow when it comes to Naming Convention.

* Must start with a letter or the underscore character
* Cannot start with a number
* Can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )
* Are case-sensitive (age, Age and AGE are three different variables).
* Cannot be any of the Python keywords


## Legal Names
Below are various LEGAL ways to give a descriptive name for a Jedi Warrior
```Python
jedi = 'Yoda'
jedi_warrior = 'Yoda'
_jedi = 'Yoda'
_jedi_warrior = 'Yoda'
jediWarrior = 'Yoda'
JEDI = 'John'
jedi1 = 'Yoda'
```

## Illegal Names
Python will generate an error if you name it like this.  It will not run.
```Python
3jedi = 'Yoda'
jedi-warrior = 'Yoda'
jedi warrior = 'Yoda'
```
* As expressed above, can't start with a number
* As expressed above, can't contain a Hyphen (`-`)
* As expressed above, has to be one String Literal.