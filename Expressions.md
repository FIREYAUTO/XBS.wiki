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
set a = ["Hello","World!"];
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
<Expression> // <Expression> #Floor Divide (math.floor(a/b))
<Expression> ^ <Expression> #Exponent
<Expression> % <Expression> #Modulus
~<Expression> #Round
```
Example
```
set a = 1 + 1;
set b = 2 * 3;
```
# Typed XBS
> This is a feature that is **only** available in `Typed XBS`. To use this feature, please make sure you're using Typed XBS.

In Typed XBS, expressions are parsed differently in some cases. In regular XBS, expressional parsing only happens during a specific state, like making a variable for example. In Typed XBS, expressional parsing can happen as if it were a chunk of code; this makes it possible to do things previously impossible.
```
(log|print)("Hello, world!") #This will not work in regular XBS
```
***
### Bitwise Operators
```
<Number> && <Number> #Bitwise And
<Number> || <Number> #Bitwise Or
<Number> ^^ <Number> #Bitwise Xor
<Number> << <Number> #Bitwise Zero fill left shift
<Number> >> <Number> #Bitwise Zero fill right shift
<Number> &> <Number> #Bitwise Signed right shift
~~ <Number> #Bitwise Not
```
***
### Expression Strings
Expression Strings are strings that allow you to have expressions inside of them.
```
set Name = "Hello";
log(`Hello, my name is {Name}`);
```
***
### Range Syntax
You are allowed to create an array between a min and max value in XBS. The syntax to do this is: `..`
```
<Number> .. <Number>
```
Example:
```
set x = 1..5
log(x)
#>
Expected Output:
1,2,3,4,5
<#
```
***
### Pipe Operator
The pipe operator `|>` is very useful for performing multiple expressions with the same inputs. Here's how to use it:
```
|>(<Expression>,<...Expressions>)<Complex Expression>
```
The usage above probably doesn't make much sense, so I'll provide some examples which should clarify some things.
```
#Adds a value called "hi" to both objects x & y
set x = {}
set y = {}
|>(x,y):hi=true;
log(x.hi); #true
log(y.hi); #true

#Calls both functions with "Hello, world!"
|>(log,warn)("Hello, world!");

#Makes an array with both indexes of "hi" in both objects x & y
set x = {hi="Works"};
set y = {hi="Yep"};
set z = |>(x,y).hi;
log(z[0]); #Works
log(z[1]); #Yep
```
Another usage is like below. The `ArrayAdd` function and the pipe operator both do the same thing in this case:
```
func ArrayAdd(Array:array,Number:number):array{
	set NewArray:array = [];
	each Array as k,v {
		NewArray:[k]=v+Number;
	}
	send NewArray;
}

set Array:[number] = [1,2,3];

log(ArrayAdd(Array,1));
log(|>(*Array)+1);
```
### Expressional Pipe Operator
The expressional pipe operator `<|` allows you to parse an expression with multiple values. The only difference is that each value is stored as a variable called `_`. 
```
<|(<Expression>,<...Expressions>)<Expression>; #A new variable "_" was made, it represents each value inside of the expressional pipe operator arguments
```
Examples:
```
#This example combines the pipe operator & the expressional pipe operator.
set x = {
	t={}
}
|>(x,x.t):Test="Hello, world!";
<|(*|>(x,x.t).Test)=>log(_);

#This example uses an Add function which can add as many arguments as you put in.
func Add(*Numbers:[number]=[]):number {
	set Result:number = 0;
	<|(*Numbers)=>Result+=_;
	send Result;
}

log(Add(1,2,3)); #6
```