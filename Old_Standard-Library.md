# Introduction
This page will cover the **Typed XBS** Standard Library Globals. This page is not done yet, so please be patient.
> To understand the formatting for function parameters in this page, you must have knowledge in XBS array unpacking & XBS typed variables
***
# Globals
## Functions
> `log(*Arguments:[any]):null`<br>This function will write all of its arguments to the document, it was intended for web-usage when it was made.

> `warn(*Arguments:[any]):null`<br>This function will write all of its arguments to the document, but in an orangish-yellow color.

> `info(*Arguments:[any]):null`<br>This function will write all of its arguments to the document, but in a bluish color.

> `error(Message:string):null`<br>This function will cause XBS to throw an error, stopping the rest of the code from running

> `type(Argument:any):string`<br>This function will return a string that has the type of the given argument. A list of all valid types it can return: `object, string, number, function, boolean, array, null`.

> `tostring(Argument:any):string`<br>This function will turn the given argument into a string.

> `toint(Argument:any):number`<br>This function will turn the given argument into an integer.

> `tofloat(Argument:any):number`<br>This function will turn the given argument into a float.

> `pcall(Callback:function,*Arguments:[any]):[boolean,any]`<br>This function will call the given function with the given arguments but in a protected environment, so errors won't stop the completion of the code. It will return an array that has a boolean and the results of the function. The boolean determines if it was successfully completed.

> `load(Code:string,Globals:object):function`<br>This function will return a function that runs the given code with the given globals.

> `rnd(Min:number,Max:number):number`<br>This function will return a number between the min and max numbers. **This function is deprecated, and replaced by `math.random`**.

> `time():number`<br>This function will return the number of seconds since the Unix Epoch timestamp.

> `delay(Seconds:number,Callback:function,*Arguments:[any]):null`<br>This function will call the given function with the given arguments after the amount of given seconds passes. **This function may cause issues which can break the current XBS interpreter**.

> `rawget(Object:object|array,Name:any):any`<br>This function will index the object/array without calling any `__index` methods.

> `rawset(Object:object|array,Name:any,Value:any):null`<br>This function will set the index in the object/array without calling any `__setindex` methods.
***
## Objects
***
## Libraries