Global settings allow you to create custom XBS systems in the parent language. You can only set global settings in XBS, you cannot get them. Creating a global setting will add the value to the `GlobalSettings` object in the result object after running the code.

```
@ <Variable Name> = <Expression>
```
Example:
```
@type = "module";
@export = func(Text){
    log(Text);
}
```