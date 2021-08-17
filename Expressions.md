# Expressions
### Lists
Lists are very important for storing data. There are two types of lists: Arrays & Objects. An array is a list that has numbered keys. An object is a list that has keys you can set.
```
#> Array <#
[<...Expressions>]
#> Object <#
{<Identifier | Constant> = <Expression>}
```
Example
```
set a = ["Hello""World!"];
set b = {"Hello"="World"};
```
***
### Comparisons
Comparisons are the most important feature if you want to compare one thing from another, it allows you to check if variables equal other variables/expressions. _Pro tip:_ Putting ``()`` around expressions will force the expression inside to be parsed separately from the outer expression.
```
<Expression> & <Expression> #And
<Expression> | <Expression> #Or
<Expression> == <Expression> #Equals
<Expression> >= <Expression> #Greater than or equal to
<Expression> <= <Expression> #Less than or equal to
<Expression> > <Expression> #Greater than
<Expression> < <Expression> #Less than
<Expression> != <Expression> #Not equals
! <Expression> #Not
```
Example
```
set a = 1 == 1;
set b = 2 > 1;
set c = !false;
```
***
### Operators
Operators are for math operations. They allow you to add, subtract, multiply, divide, ect. expressions.
```
<Expression> + <Expression> #Add
<Expression> - <Expression> #Subtract
<Expression> * <Expression> #Multiply
<Expression> / <Expression> #Divide
<Expression> ^ <Expression> #Exponent
<Expression> % <Expression> #Modulus
~<Expression> #Round
```
Example
```
set a = 1 + 1;
set b = 2 * 3;
```