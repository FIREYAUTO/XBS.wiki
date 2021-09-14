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
### TypeSet