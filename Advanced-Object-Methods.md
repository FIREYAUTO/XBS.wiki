# Advanced Object Methods
There are methods you can add to objects that allow you to manipulate math operations and indexing. There isn't any name for these types of methods yet.
### Methods
```
__add = func(self,Value) #Fires when the "add" operator is called on this object
__sub = func(self,Value) #Fires when the "sub" operator is called on this object
__mul = func(self,Value) #Fires when the "mul" operator is called on this object
__div = func(self,Value) #Fires when the "div" operator is called on this object
__pow = func(self,Value) #Fires when the "pow" operator is called on this object
__mod = func(self,Value) #Fires when the "mod" operator is called on this object
__index = func(self,Name) #Fires when the object is indexed
__setindex = func(self,Name,Value) #Fires when an index in the object is set
__unm = func(self) #Fires when the "unm" operator is called on this object
__fdiv = func(self,Value) #Fires when the "floor div" operator is called on this object
```
***
### Raw Functions
But hold onto your methods! We aren't done here yet. The most important functions to interact with these methods are `rawget` and `rawset`. Those two functions bypass calling the methods, no matter what. The code below is an example of using `rawget` and `rawset`.
```
set x = {
    a="Hello, world!";
    __index=func(self,n){
        send rawget(self,n);
    };
    __setindex=func(self,n,v){
        if (n=="a"){send}
        rawset(self,n,v);
    };
}
log(x.a);
x:a="Changed";
log(x.a);
```