# Typed XBS
> These are features that are **only** available in `Typed XBS`. To use these features, please make sure you're using Typed XBS

In Typed XBS, anything that has a type assigned to it will error if it's set to a type that doesn't match its own.
### Typed Variables
```
set <Name>:<Type> = <Expression>
```
Example:
```
set String:string = "Hello, world!";
set Number:number = 0;
set Bool:boolean = true;
set Function:function = func(){}
set Array:array = [];
set Object:object = {};
set Null:null = null;
```
***
### Typed Function Parameters
```
func <Name>(<Name>:<Type>=<Default>,...){<Code>}
```
Example:
```
func Add(a:number,b:number){
    send a+b;
}
```
***
### Typed Function Returns
```
func <Name>(<Name>:<Type>=<Default>,...):<Type>{<Code>}
```
Example:
```
func Add(a:number,b:number):number{
    send a+b;
}
```
***
### Function Varargs and Unpacking
In Typed XBS, there is vararg and array unpacking support. The syntax to use these features is `*`, but just wait. It may look confusing without examples
```
func Add(*Numbers:[number]=[]):number{
    set x = 0;
    foreach(v of Numbers){
        x+=v;
    }
    send x;
}
set Numbers:[number] = [1,2,3];
log(Add(*Numbers)) #Output should be "6"
```
Another example:
In the XBS code editor, the `ucall` function is a function added by JS to the standard library. Its functionality was designed before array unpacking. Both functions do the same thing.
```
ucall(log,["Hello,"," world!"]);
log(*["Hello,"," world!"]);
```
`ucall` JS Source:
```js
Library.Standard.AddGlobal("ucall",function(callback,params){
    if (params instanceof Array){
        return callback(...params);
    } else {
        return callback(params);
    }
});
```
***
### Typed Objects
```
set <Name>:object = {
    <Name>:<Type>=<Expression>,
}
```
Example:
```
set Test:object = {
    Name:string = "Name Here",
}
```
## DataType Methods
In Typed XBS, datatypes like `string` and `array` both have custom methods. Unlike regular XBS, the custom methods require you to `selfcall` instead of `propcall`. Although, you are still welcome to use the parent language's datatype methods as long as XBS doesn't override them. Here is an example of custom datatype methods:
```
set x:string = "Hello, world!";
log(x::reverse());
log(x::at(0)::char());
```
# Type Checking
Added in _v0.0.1.0_, XBS has a new type checking system that allows for a lot of customizable types.
### SetType
There is a `settype` keyword which allows you to create custom types.
```
settype <Name> = <Type>
```
Example:
```
settype StringOrNumber = string | number;
settype NumberArray = [number];
settype NumberObject = {[string]:number};
```
### Type Operators
```
<Type> | <Type> #Union operator; allows to check if a type is one or another
<Type> & <Type> #Concat operator; checks the type with both given types.
?<Type> #IsNull operator; allows types to be null or the given type.
[<Type>] #Array type; forces array indexes to be a given type.
{[<Type>]:<Type>} #Typed-Object type; forces object keys and values to be their respective types
{<Identifier|Constant>:<Type>} #Object type; forces the given key in the object to be the given type
```
### Valid Types
Below is a list of all valid XBS built-in types:
```
any, string, number, function, array, object, boolean, null
```
***
### Advanced Chunk Parsing Operator
In Typed XBS, there is an operator that allows you to parse code as if it were a chunk. The `=>` operator is very risky to use though, as it may not always work. Here is an example of this feature being used.
```
func equals1(x){
	(x==1)&=>send true;send false;
}

log(equals1(1));
log(equals1(2));
```
Notice how we didn't need to use an if statement to do this and it produces the same result.