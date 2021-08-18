# Global Settings
When you call the `XBS.Run` function, it will return an object that has another object inside it called `GlobalSettings`. Global Settings are settings defined in the XBS code itself, and allow you to create modules and exports if used correctly. To define a new global setting, use the `@` keyword.
```
@<Name> = <Expression>
```
Example:
```
@type = "module"
```
***
### One Usage
I wrote a code editor for XBS, and it comes with an extension to the Standard library. It adds a `require` function. Here is how requires work
> **ReadOnly** Module
```
class ReadOnly {
	construct=func(self Props){
		send new window.Proxy with [Props;{
			get=func(self n){send self[n];};
			"set"=func(self){send}
		}];
	};
}
@type="module";
@exports=ReadOnly
```
> **Main Script**
```
set ReadOnly = require("ReadOnly");
set x = new ReadOnly with [{Hello="World"}];
log(x.Hello);
x:Hello="Test";
log(x.Hello);
```
**Require** in JS
```js
Library.Standard.Globals.require = function(name){
	if (Requires.hasOwnProperty(name)){
    	return Requires[name];
    }
    let Save = SaveObject[name];
    if (!Save){
    	throw new CodeError(`Attempt to require an invalid script "${name}"`);
    }
    let Result = RunCode(Save.Code,name);
    if (Result.GlobalSettings.type!="module"){
    	throw new CodeError(`Attempt to require an invalid module "${name}"`);
    }
    Requires[name]=Result.GlobalSettings.exports;
    return Result.GlobalSettings.exports;
}
```
Found at [XBS Code Editor](https://js.do/FIREYAUTO/xbscodeeditor)