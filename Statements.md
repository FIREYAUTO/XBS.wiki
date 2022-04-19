Statements are chunks of code that lay the foundation for expressions and other operations.

# Flow Control
***
## Conditional Statements

### If Statement
The if statement will run code if the given conditions are met.

```
if ( <Exression> ) {
    <Code>
} elif ( <Expression> ) {
    <Code>
} else {
    <Code>
}
```

### As Statement
The as statement will run the code as long as the condition is met, each part of the stack inside the code is checked to see if the requirements are still met.

```
as <Expression> {
    <Code>
}
```
Example:
```
set x = 1;
as x == 1 {
	log("x = 1");
	x = 2;
	log("x = 1");
}
```

### Switch Statement
The switch statement is similar to an if-else chain statement, although it's a much better practice. It will run the cases if they match the original expression, and if there is a `def` case, it will run if no other cases matched the requirement.

```
switch <Expression> {
    case <Expression> {
        <Code>
    } case <Expression> {
        <Code>
    } def {
        <Code>
    }
}
```

### Try Statement
The try statement will run the given code in a protected environment, allowing for errors to be caught inside the `catch` block

```
try {
    <Code>
} catch <Variable Name> {
    <Code>
} finally {
    <Code>
}
```

***
## Loops

### For Loop
The for loop allows you to run a loop a precise amount of times, with a custom increment. Will run the code until the given condition is not met.

```
for ( <Variable Declaration> ; <Condition> ; <Variable Increment> ) {
    <Code>
}
```
Example:
```
for(set i=1;i<=10;i++){
	log(`{i} is even? {i%2==0}`);
}
```

### Foreach Loop
The foreach loop will loop through a list or object, allowing for multiple types of looping. The foreach-in will use the keys in the provided list, while a foreach-of will use the value. If you use a foreach-as loop, it will use both key and value, requiring two variable names.

```
foreach ( <Variable Names> <as|of|in> <Expression> ) {
    <Code>
}
```
Example:
```
set x = [1,2,3];
foreach(k,v as x){
	log(k,v);
}
```

### While Loop
The while loop will loop the given code until the condition is not met; pretty much the most basic loop this language offers.

```
while ( <Expression> ) {
    <Code>
}
```

### Repeat Loop
The repeat loop will loop a precise amount of times. The `as <Variable Name>` is completely optional.

```
repeat <Number> as <Variable Name> {
    <Code>
}
```

***
## Stack Manipulators

A stack is a block of code with its own properties, basically any block of code.

### Send Statement
The send statement will return data out of a function, halting the completion of the function.

```
send <Expression>
```

### Stop Statement
The stop statement will stop a loop.

```
stop
```

### Continue Statement
The continue statement will stop the current iteration of a loop.

```
continue
```

### Exit Statement
The exit statement will stop the completion of the current stack.

```
exit
```

### StackUp Statement
The stackup statement will run the given code in the parent stack, allowing for some hacky ways to manipulate the language.

```
stackup {
    <Code>
}
```

***
# Variables
***
## Declaration

### Set
The set statement allows you to declare variables. After the first variable declaration, if you put a comma, you can repeat the process of putting `<Variable Name> = <Expression>` to declare another variable without redefining the original keyword. This also works with `const` and `upvar`.

```
set <Variable Name> = <Expression>
```

### Const
The const statement allows to define constant variables, which cannot be changed.

```
const <Variable Name> = <Expression>
```

### Upvar
The upvar statement allows you to declare a variable in the upper stack, which can be used by `define` statements to add variables to a scope.

```
upvar <Variable Name> = <Expression>
```

### Let

The `let` statement is an alternative to the `set` statement.

```
let <Variable Name> = <Expression>
```

### Functions
The func keyword allows you to define a function. The parameters of the function aren't required to have a `= <Expression>`, as this is an optional default for the given parameter.

```
func <Variable Name> ( <Name> = <Expression>, ... ) {
    <Code>
}
```
Extra Information:

Functions allow for vararg parameters, which is a type of parameter which is an array, but when calling the function you can use as many arguments as you want.
```
func <Variable Name> ( * <Name> = <Expression>, ... ) {
    <Code>
}
```
Example (Advanced):
```
func Add(*Numbers = []){
	set Result = 0;
	foreach (Number of Numbers){
		Result += Number;
	}
	send Result;
}

log(Add(1,2,3)) #6
```
Function parameters also allow for const variables, although the syntax is different from traditional const declarations.
```
func <Variable Name> ( <Variable Name> <<const>> ) {
    <Code>
}
```
Example:
```
func Test ( Name <const> ) {
	try {
		Name = "This errors";
	}catch Error{
		log(Error);
	}
	log(Name);
}

Test("Hello, world!");
```

### Define
The define statement will declare a variable with a define object, which allows you to run a block of code without calling a function

```
define <Variable Name> {
    <Code>
}
```
Running define objects:
```
define Test {
    log("Hello, world!");
}
<<Test;
```

### Class
The class statement is extremely important for object-oriented programming. It allows you to create custom classes which can be created using the `new` operator. Class Statements can be found on a separate wiki page.

```
class <Variable Name> {
    <Class Statements>
}
```

### Destruct
The destruct statement allows you to declare many variables from within an object.

```
destruct [ <Variable Name>, ... ] <Expression>
```
Example:
```
destruct [Hello,World] {Hello="World",default="None"};
log(Hello,World); #World,None
```
You can also define constants in the destruct statement the same way as a function parameter.
```
destruct [ <Variable Name> <<const>>, ... ] <Expression>
```
Example:
```
destruct [ Test <const>	] { Test = true };
log(Test);
Test = false; #This errors
```

***
# Others
***
### Chunk Statement
The chunk statement runs the given block of code--it doesn't require any form of condition. This was mainly added to allow for some kind of obfuscation.

```
chunk {
    <Code>
}
```

### Using Statement
The using statement will run the given code in a special stack which inherits all properties in the given object, excluding the list of provided identifiers. Each inherited property is declared as a variable. The `exclude [ <Variable Name>, ... ]` is optional  

```
using <Expression> exclude [ <Variable Name>, ... ] {
    <Code>
}
```
Example:
```
using {Hi=true,log=false} exclude [log] {
    log(Hi); #true
}
```

### Del Statement
The del statement allows you to delete variables, although this may have issues with asynchronous stacks running separately from this one.

```
del <Variable Name>
```

### Unset Statement
The unset statement allows you to unset indexes in lists or objects. An example would be `unset Hello.World`.

```
unset <Expression>
```

### Swap Statement
The swap statement allows you to swap variables.

```
swap <Variable Name> <Variable Name>
```

### Lockvar Statement
The lockvar statement will lock the given variable, making it a constant.

```
lockvar <Variable Name>
```