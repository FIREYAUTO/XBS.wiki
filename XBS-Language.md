# XBS Language
## Variable Delcaration
```
set <Name> = <Expression>
```
Example:
```
set Hello = "World!";
```
***
## Function Delcaration
```
func <Name>(<Parameters>){}
func (<Parameters>){}
```
Example:
```
func Hello(World Test){}
set x = {
    Test=func(a b){}
}
```
***
## If Statements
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
## Loops
```
for (<Name>=<Expression | Number>;<Expression | Number>;<Expression | Number>){}
foreach (<Name List> <None | in | of> <Expression | List>){}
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
#> For Each Loop (Both) <#
foreach (k,v ["Hi"]){
    log(k+": "+v);
}
#> While Loop <#
while (true){
    log("Hello, world!");
}
```
***
## Del & Unset
```
del <Name>
unset <Expression | Index>
```
Example
```
set Hi = true;
del Hi;
set Test = {Hi=true}
unset Test.Hi;
```
***
## Classes
```
class <Name> extends <Expression | Class> with super {}
```
Example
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
## New & With
```
new <Expression | Class> with <Expression | Array>
```
Example
```
class Test {
    construct=func(self Name){
        self:Name = Name;
    }
}
set x = new Test with ["Hello, world"];
log(x.Name);
```