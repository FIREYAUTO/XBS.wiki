The type system in XBS allows you to declare types for variables, parameters, values in objects, and more.

# Declaring Types
***
## Variables

### set
```
set <Variable Name>: <Type> = <Expression>
```

### const
```
const <Variable Name>: <Type> = <Expression>
```

### upvar
```
upvar <Variable Name>: <Type> = <Expression>
```

### let

```
let <Variable Name>: <Type> = <Expression>
```

### destruct
```
destruct [ <Variable Name>: <Type>, ... ] <Expression>
```

### Foreach & Each Loops
You can declare types in foreach & each loops.
```
foreach ( <Variable Name>: <Type>, ... <in | of | as> <Expression> ) {
    <Code>
}

each <Expression> as <Variable Name>: <Type>, ... {
    <Code>
}
```

## Functions

### Parameters
You can specify the parameter types.
```
func <Variable Name> ( <Variable Name>: <Type>, ... ) {
    <Code>
}
```
Example:
```
func Add( Number1: number, Number2: number ) {
	send Number1 + Number2;
}
```

### Return Type
You can specify the return type of a function.
```
func <Variable Name> ( <...Parameters> ): <Type> {
    <Code>
}
```
Example:
```
func Add( Number1, Number2 ): number {
	send Number1 + Number2;
}
```

## Objects
You can declare types for values in objects.
```
{ <Identifier | Constant | [<Expression>]>: <Type> = <Expression>, ... }
```
Example:
```
{
	Name: string = "Name Here",
	Pi: number = 3.14,
	On: boolean = true
}
```

# Default Types
There are default types in XBS. Each type corresponds to its counterpart in the parent language.
```
string, number, boolean, object, array, function, null, any
```
***
# Type Syntax
***
## Basic Operators

```
<Type> & <Type>    #Type Join Operator (Checks if the data matches both types)
<Type> | <Type>    #Type Or Operator (Checks if the data matches the first type or the second type)
? <Type>    #Is Null Operator (Checks if the data matches the given type or if it matches null)
! <Type>    #Type Not Operator (Checks if the data doesn't match the given type)
```
***
## Lists

### Array Type
```
[ <Type> ]    #Array Type (Checks if all the values in the array matches the given type)
```

### Object Type
There are two types of object types: Typed Keys, Named Keys
```
{ [ <Type> ]: <Type> }    #Typed Keys (Checks if all keys and values match their corresponding type)
{ <Identifier>: <Type> }    #Named Keys (Checks if the values in the object match their corresponding type)
```
***
## Other Type Syntax
### Function Return Types
```
(): <Type>
```
### Type Templates
Type templates are another form of type customization.
```
<Type> < <Type>, ... >
```
Example:
```
settype arr <a> = [a];

set x: arr <number> = [1,2,3];
```
***
# Custom Types
Using the `settype` statement, you can define a custom type.
```
settype <Variable Name> = <Type>
```
You can also declare type template names in the `settype` statement.
```
settype <Variable Name> < <Variable Name>, ... > = <Type>
```
***
# Type Checking
Using the type check operator (`:=`), you can check if the given expression matches the given type.
```
<Expression> := <Type>
```
***
# Type Coercion
There are multiple statements that allow you to add to types on variables
### VarType
The `vartype` statement allows you to set the type of the given variable under the following conditions separately:
* The variable is a constant **but** doesn't have a type
* The variable's type is not locked
```
vartype <Variable Name> = <Type>
```
### LockType
The `locktype` statement allows you to lock the type of the given variables.
```
locktype <Variable Name>, ...<Variable Name>
```