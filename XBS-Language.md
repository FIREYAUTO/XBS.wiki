# XBS Language
This page is holds all the information about the syntax with keywords, if you're looking for expressions, go to the expressions page.
### Variable Declaration
Variables are by far the most important part in a programming language. They allow you to save a given value to memory. Setting variables in **XBS** is pretty simple, as performed in the example below.
```
set <Name> = <Expression>
```
Example:
```
set Hello = "World!";
```
***
### Function Declaration
Functions are also up there on being very important. They allow you to run a block of code with inputted arguments as many times as you'd like. In **XBS**, functions are easy to create.
```
func <Name>(<...Parameters>){}
func (<...Parameters>){}
```
Example:
```
func Hello(World,Test){}
set x = {
    Test=func(a,b){}
}
```
***
### If Statements
If statements are important for determining if the code in the block should run or not, depending on the input. If statements in **XBS** are similar to many other languages, but the main difference is that we use `elif` here.
```
if (<Expression>){

} elif (<Expression>){

} else {

}
```
Example:
```
if (true){
    log("Hello");
}
```
***
### Loops
Loops are essential to a programming language. In XBS, loops can be complicated depending on what you need them for. Basic `for` loops are simple, but may look complicated to an untrained eye. The `for` loop requires 3 expressions, all of which should be numbers. The first expression is the value that the variable will get, and the second is the maximum number until the loop stops. The third expression is the increment, which will add its value to the variable's value. Next up, you have a `foreach` loop; they are also difficult to understand. Basically,  a `foreach` loop will loop through the given array, but there are multiple types of foreach. First, you have a `foreach` loop with `in`. When you have `in` in the loop, it will use the key in the list, and the key will be set to the variable name. Next, you have a `foreach` loop with `of`. When you have `of` in the loop, it will use the value in the list, and the value will be set to the variable name. Lastly, `foreach` with none of what I just mentioned, they are the most complex type, but provide an easier workflow if you want both **key** & **value** in the given list. _Pro tip_: `foreach` loops that have two variables can have the `as` keyword after to provide more readability.
```
for (<Name>=<Expression | Number>;<Expression | Number>;<Expression | Number>){}
foreach (<Name List> <as | in | of> <Expression | List>){}
while (<Expression>){}
```
Example:
```
#> For Number Loop <#
for (i=1;10;1){
    log(i);
}
#> For Each Loop (In) <#
foreach (k in ["Hi"]){
    log(k);
}
#> For Each Loop (Of) <#
foreach (v of ["Hi"]){
    log(v);
}
#> For Each Loop (None & As) <#
foreach (k,v ["Hi"]){
    log(k+": "+v);
}
foreach (k,v as ["Hi"]){
    log(k+": "+v);
}
#> While Loop <#
while (true){
    log("Hello, world!");
}
```
***
### Del & Unset
`del` & `unset` are keywords to delete and remove variables & indexes from lists. `del` is used to delete variables. `unset` is used to remove indexes from a list.
```
del <Name>
unset <Expression | Index>
```
Example:
```
set Hi = true;
del Hi;
set Test = {Hi=true}
unset Test.Hi;
```
***
### Classes
Classes are essential to OOP, as they allow you to create objects based off the given class. There are multiple ways to interact with classes. The most complex class you could create is a `with super` class. `with super` classes can only be created as an extended class. It adds a **super** function to the class construct function. Calling the **super** function will call the upper class's construct function with the given arguments. Extended classes without ``with super`` will call the upper class's construct function with all the parameters in the called construct function.
```
class <Name> extends <Expression | Class> with super {}
```
Example:
```
class Hi {
    construct=func(self){}
}
class Hi2 extends Hi {
    construct=func(self){}
}
class Hi3 extends Hi with super {
    construct=func(self){super()}
}
```
***
### New & With
Using the keyword `new`, you can create a new object with the given class. The only way to put parameters into the class you're creating, you must use `with`, and then put an array after **Note: In typed XBS, this is optional**. The array after the `with` keyword will be the parameters used in the **construct** function in the class.
```
new <Expression | Class> with <Expression | Array>
```
Example:
```
class Test {
    construct=func(self Name){
        self:Name = Name;
    }
}
set x = new Test with ["Hello, world"];
log(x.Name);
```
***
### Destructuring
Destructuring in XBS allows you to declare multiple variables at once, and it adds some unique features to help declare them properly. Introducing, the `destruct` keyword. If used correctly it might make production of some code easier. The first expression in a destructure must be an array containing identifiers for the names of the variables. The next expression must be an object with the variable names declared with values. If there is a `default` index inside the object, all variable names not found inside the object will be replaced with the `default` value
```
destruct [<...Names>] {<...Names=Values>}
```
Example:
```
destruct [Hello,World] {
    default = "Invalid";
    Hello = "World";
};
log(Hello)
log(World)
```
***
### Stop & Send
`stop` & `send` are both keywords to interrupt a loop or a function's completion. `stop` will stop a loop from running; it takes 0 arguments and cannot return anything. `send` will stop a function from running, and will return the expression after.
```
stop
send <Expression>
```
Example
```
for (i=1;10;1){
    if (i>3){
        stop
    }
    log(i)
}
func test(){
    send "Hi"
}
log(test())
```
***
### IsA
The `isa` keyword is used to check if the object is an instance of a class. It currently does not allow you to check if it's a class of a defined class inside the code. **Note: In `Typed XBS`, the last sentence is invalid**
```
<Expression | Object> isa <Expression | Object>
```
Example:
```
log({} isa object)
```
> In Typed XBS, the `isa` keyword will work with classes that you've defined in your code.
***
### Using
The `using` keyword can be lesser known and more complex. It's purpose is to provide an easy workflow when calling methods inside of objects. When using the `using` keyword, you put an object after it that you want to use. It will use the methods in the object inside the block of code instead of you having to index the object yourself. **Note: In Typed XBS, there is an extension to the `using` statement called `exclude`.**
```
using <Expression | Object> { <Code> }
```
Example:
```
set x = 2;
using math {
	x=pow(x,3);
}
log(x);

#Typed XBS Exclude

using math exclude [log] {
    log(sin(rad(90)));
}
```
***
### Swap
There is a `swap` keyword that allows you to swap to variables.
```
swap <v1> <v2>
```
Example:
```
set x = 1;
set y = 2;
swap x y;
log(x);
log(y);
```
# Typed XBS Keywords
> These are features that are **only** available in `Typed XBS`. To use these features, please make sure you're using Typed XBS
### Switch
The `switch` keyword is very similar to its JS counterpart, but there is a difference that makes it slightly superior.
```
switch (<Expression>){
    case (<Expression>){<Code>}
    def {<Code>}
}
```
Example:
```
func SwitchTest(x){
	switch(x){
		case(1){
			log("x is 1");
		}case(2){
			log("x is 2");
		}def{
			log("x didn't match any cases");
		}
	}
}

SwitchTest(1);
SwitchTest(2);
SwitchTest(3);
```
***
### Const
The `const` keyword is the same as the `set` keyword, except the declared variable is a constant. This means the variable cannot be changed.
```
const <Name> = <Expression>
```
Example:
```
const Hello = "World!";
```
***
### Repeat
The `repeat` keyword is used to loop a block of code a specific number of times easily. Some extra features to the `repeat` loop is that you can have a variable representing the current loop number.
```
repeat <Number> {
    <Code>
}
#With Variable
repeat <Number> as <Name> {
    <Code>
}
```
Example:
```
repeat 4 {
    log("Hello, world!");
}
#With Variable
repeat 4 as i {
    log(i);
}
```
***
### Chunk
In Typed XBS, there is a `chunk` keyword. This keyword allows you to run a block of code separately from another without any conditional statements. This keyword should mainly be used when using the advanced chunk parsing operator `=>`. 
```
chunk {
    <Code>
}
```
Example:
```
func equals1(x){
	(x==1)&=>chunk{
		log(x+"==1");
		send true
	};send false;
}

log(equals1(1));
log(equals1(2));
```
***
### Try & Catch
The `try` statement allows errors to be caught by a `catch` statement. The code below should explain more
```
try {
    <Code>
} catch (<VariableName>) { #The "catch" keyword is required after a "try" statement
    <Code>
} finally { #This "finally" keyword is optional
    <Code>
}
```
Example:
```
func GreaterThan10(a:number){
	try {
		if (a>10){
			error("Greater than 10!");
		}
		send false;
	}catch(e){
		send(e);
	}
}

log(GreaterThan10(10));
log(GreaterThan10(11));
```
***
### Define & Placement Operator
The `define` keyword allows you to define a variable as a chunk of code, which can be ran using the placement operator `<<`. The placement operator might be confusing due to it being the same operator as left bit-shift operator; the only difference is that the left bit-shift operator is used in complex expressions while the placement operator is not.
```
define <Name> as {
    <Code>
}

<< <Name>
```
Example:
```
define Test as {
	log("Hello, world!");
	log("Works");
}

<<Test;
<<Test;
```
***
### Istype
The `istype` keyword is similar to an if statement, but it allows you to check if the type of an expression is a given type. You can choose whether or not the code will error with another keyword, `doerror`.
```
istype <Expression> as <Type> <Optional Keyword: doerror> <Optional Code Block>
```
Examples:
```
istype 100 as number {
	log("Yep!");
}

try {
	istype 100 as string doerror;
}catch(e){
	log(e);
}

istype 100 as object {
	log("Yes!");
} else {
	log("No!");
}

istype 100 as number {
	log("Yes!");
} else {
	log("No!");
}

istype 100 as string doerror {
	#Nothing can reach this code, so no need to add anything
}
```
***
### Each
The `each` keyword is identical to a foreach-as loop. It's function was added to allow easier creation of these types of loops.
```
each <Expression> as <KeyVariableName>,<ValueVariableName> {
    <Code>
}
```
Example:
```
each ["Hello, world"] as k,v {
    log(k,v);
}
```
***
### LockVar
The `lockvar` keyword allows you to force existing variables to become a constant.
```
lockvar <Variable Name>
```
Example:
```
set Hi = "Hello";
Hi = "Works";
lockvar Hi;
Hi = "This errors";
```
***
### Continue
You are allowed to skip the current iteration of a loop using the `continue` keyword. This does have some bugs though, because of the current system interpreting XBS.

Example:
```
for(i=1;10;1){
    if(i>5){continue}
    log(i)
}
```
***
### UpVar
You can create variables in the upper block by using the `upvar` keyword. This may not always work as intended, and was really added to make some types of obfuscation easier.
```
upvar <Name> = <Expression>
```
Example:
```
define up {
    upvar hi:string = "Hello, world!";
}

<<up
log(hi); #Hello, world!
```
***
### Exit
Using the `exit` keyword you can exit the current stack (Aka any block of code). May cause bugs.

Example:
```
func equals1(x){
	(x<1)&=>exit;
	log(`x=1? {x==1}, x is {x}`);
}

equals1(0);
equals1(1);
equals1(2);
#>
Output:
x=1? true, x is 1
x=1? false, x is 2
<#
```
***
### As Statement
You've most likely seen the `as` keyword before. It's used in foreach loops and each loops! But, this keyword has another use which can be very useful for some programs. Its main functionality can be complex, but should make more sense after I discuss it. The as statement requires an expression; this expression is very important for how the code will be interpreted. After the expression, you put a code block. Code blocks are ran in the CondState function in the interpreter, which checks for things like returns or other similar keywords. The as statement modifies this, and before every expression in the code it will check if the expression you gave is true; if it's not it will stop the execution of code inside the main as statement code block. Hopefully this all made sense.
```
as <Expression> {
    <Code>
}
```
Example:
```
set x = 1;
log("Reached");
as x == 1 {
    log("Reached too!");
    x = 2;
    log("Not reached!");
}
```