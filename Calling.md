# Calling
Calling is used to call functions and methods inside classes/objects. There are 3 types of calling, all of them are important in their own ways.
### Regular Calling
Calling functions is as easy as below, the most common method of calling
```
func add(a b){
    send a + b;
}
log(add(1 2));
```
***
### Self Calling
Self calling is used for methods of objects. The first parameter of self calling will be the object you're calling the function with.
```
set x = {
    props={name="Hello, world!"}
    get=func(self n){
        send self.props[n];
    }
}
log(x::get("name"));
```
***
### Prop Calling
Prop calling is the most complex, and it was added to prevent issues with JS references. Prop calling is basically self calling, but the first parameter will not be the object you're calling the function with.
```
set s = "Hello, world!";
set r = s->split("")->reverse()->join("");
log(s);
log(r);
```