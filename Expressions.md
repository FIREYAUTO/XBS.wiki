Expressions are parts of code that allow for manipulating data much more.

# Basic Operators

## Math Operators
Math operators allow you to perform mathematical calculations

```
<Expression> + <Expressions>    #Add
<Expression> - <Expressions>    #Subtract
<Expression> * <Expressions>    #Multiply
<Expression> / <Expressions>    #Divide
<Expression> % <Expressions>    #Modulus
<Expression> ^ <Expressions>    #Exponent
<Expression> // <Expressions>    #Floor Divide
<Expression> %% <Expressions>    #Percent Of ((E1/100)*E2)
~ <Expression>    #Round
- <Expression>    #Negative
``` 

## Conditional Operators
Conditional operators allow you to compare expressions

```
<Expression> == <Expression>    #Equals
<Expression> > <Expression>    #Greater than
<Expression> >= <Expression>    #Greater than or equal to
<Expression> < <Expression>    #Less than
<Expression> <= <Expression>    #Less than or equal to
<Expression> != <Expression>    #Not Equals
<Expression> := <Type Expression>    #Equals Type
<Expression> ?? <Expression>    #Returns the second expression if the first expression is null.
```

## Logical Operators
Logical operators allow you to group expressions.

```
<Expression> & <Expression>    #And
<Expression> | <Expression>    #Or
! <Expression>    #Not
```

## Bitwise Operators
Bitwise operators allow you to perform bitwise operations on expressions.

```
<Expression> && <Expression>    #Bitwise And
<Expression> || <Expression>    #Bitwise Or
<Expression> ^^ <Expression>    #Bitwise XOr
<Expression> << <Expression>    #Bitwise Zero-Fill Left Shift
<Expression> >> <Expression>    #Bitwise Zero-Fill Right Shift
<Expression> &> <Expression>    #Bitwise Right Shift
~~ <Expression>    #Bitwise Not
```
***
# Other Operators

## IsA Operator
The isa operator allows you to check if the first expression is an instance of the second expression. Used for classes.

```
<Expression> isa <Expression>
```

## In Operator
The in operator allows you to check if a specific value is inside of another. For strings, it will check if the first expression is inside the second, the same goes for lists. In objects, it will check if the first expression is a key inside the second expression.

```
<Expression> in <Expression>
```

## Indexing
Indexing allows you to get data inside of just about anything in the language.

```
<Expression> . <Identifier>
<Expression> [ <Expression> ]
```
If you are setting indexes, you can declare them as constants or with types:
```
<Expression> . <Identifier> <<const> | <settype <Type>>> = <Expression>
<Expression> [ <Expression> ] <<const> | <settype <Type>>> = <Expression>
```

## Increment & Decrement Operators
These operators allows you to increment and decrement variables or indexes.

```
<Expression> ++
<Expression> --
```

## ACP Operator
The ACP operator (Advanced Chunk Parsing Operator) parses the code in front as if it were a statement. 

```
=> <Statement>
```
Example:
```
1==1&=>set x = true; #If this is false, x will not be set to true.
```

## New Operator
The new operator allows you to create a new instance of the given class.

```
new <Expression>
```
Example:
```
set Test = new Class("Name Here")
```

## Range Operator
The range operator will return an array of the first number to the second number.
```
<Expression> .. <Expression>
```
Example:
```
1 .. 3   #The same as [1, 2, 3]
```

## Index Range Operator
The index range operator can only be used inside indexes that use the `[]` syntax. This operator will return the given array but only from the first number to the second number.
```
[ <Expression> : <Expression> ]
```
Example:
```
[1, 2, 3, 4, 5][0 : 2]    #The same as [1, 2, 3]
```

## Pipe Operator
The pipe operator is a complex operator which allows for calling multiple expressions with the same complex expression.

```
|> ( <Expression>, ... ) <Complex Expression>
```
Example:
```
set x=1,
    y=2;
log(x,y); #1,2
|>(x,y)=10;
log(x,y); #10,10
```

## EPipe Operator
The epipe operator is similar to a loop, but it will run the expression after in a new stack with a provided variable name for each value inside the `()`.

```
<| { <Variable Name> } ( <Expression>, ... ) <Expression>
```
Example:
```
func Add(*Numbers:[number]=[]):number{
    set Result:number = 0;
    <|(*Numbers)Result+=_;
    send Result;
}

log(Add(1,2,3)); #6
```

## Length Operator
The length operator will return the length of the given expression. Only works with strings and arrays
```
? <Expression>
```

## Ternary Operator
The ternary operator is basically a short-hand if-else statement. It will run and return the given expressions based off the initial condition.
```
<Expression> ? <Expression> : <Expression>
```
Example:
```
1 == 1 ? "Yes" : "No";    #Yes
0 == 1 ? "Yes" : "No";    #No
```

## Parentheses
Using parentheses will group the expression after, allowing you to control expressional parsing.
```
( <Expression> )
```

## Calling Functions
Calling functions requires you to use the `()` syntax. Using the `()` syntax after an expression is what calling is.
```
<Expression> ( <Expression>, ... )
```
Example:
```
log("Hello, world!");    #This example is used in the standard library
```

## Self-Calling Functions
Self-Calling functions is a combination of indexing and calling. Self-calling is used for object-oriented programming. When self-calling, the first parameter of a function will always be the object that you're self-calling from.
```
<Expression> :: <Identifier> ( <Expression>, ... )
```
Example:
```
Test::Print("Hello, world!");    #This example would only work if there is a function declared in an object called "Print".
```

## Array Unpacking
Array unpacking allows you to unpack arrays in specific parts of code. It will basically put all things inside the given list into the place you're unpacking it at. **Note: This will not work everywhere.**
```
* <Expression>
```
Example:
```
log(*[1,2,3]) #1,2,3
```
***
# Assignment
There are multiple assignment operators which can be used to change variables and indexes in lists.
```
<Expression> += <Expression>    #Sets the first expressions value to the first expressions value plus the second expressions value
<Expression> -= <Expression>    #Sets the first expressions value to the first expressions value minus the second expressions value
<Expression> *= <Expression>    #Sets the first expressions value to the first expressions value multiplied by the second expressions value
<Expression> /= <Expression>    #Sets the first expressions value to the first expressions value divided by the second expressions value
<Expression> %= <Expression>    #Sets the first expressions value to the first expressions value modulus by the second expressions value
<Expression> ^= <Expression>    #Sets the first expressions value to the first expressions value to the power of the second expressions value
<Expression> %%= <Expression>    #Sets the first expressions value to the first expressions value percent of the second expressions value
<Expression> //= <Expression>    #Sets the first expressions value to the floor of the first expressions value divided by the second expressions 
<Expression> ??= <Expression>    #Sets the first expressions value to the second expression if the first expression is null
```