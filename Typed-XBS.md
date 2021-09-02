#Typed XBS
> These are features that are **only** available in `Typed XBS`. To use these features, please make sure you're using Typed XBS\n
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