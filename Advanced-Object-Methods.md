Advanced object methods are functions inside classes or objects which can control some of the language syntax and features.

# List
```
__add(self, Number)    #Called when the add operator (+) is used on the object
__sub(self, Number)    #Called when the sub operator (-) is used on the object
__mul(self, Number)    #Called when the mul operator (*) is used on the object
__div(self, Number)    #Called when the div operator (/) is used on the object
__mod(self, Number)    #Called when the mod operator (%) is used on the object
__pow(self, Number)    #Called when the pow operator (^) is used on the object
__percentof(self, Number)    #Called when the percentof (%%) operator is used on the object
__floordiv(self, Number)    #Called when the floordiv (//) operator is used on the object
__isnull(self, Value)    #Called when the isnull (??) operator is used on the object
__index(self, Name)    #Called when the index operator is used on the object
__setindex(self, Name, Value)    #Called when an index in the object is being set
__eq(self, *Parameters)    #Called when the equals operator (==) is used on the object. Will be called when the not equals operator is used, but it will return the opposite value.
__leq(self, *Parameters)    #Called when the equals operator (<=) is used on the object. Will be called when the greater than or equal to operator is used, but it will return the opposite value.
__lt(self, *Parameters)    #Called when the equals operator (<) is used on the object. Will be called when the greater than operator is used, but it will return the opposite value.
__not(self)    #Called when the not operator (!) is used on the object.
__neg(self)    #Called when the unary negation operator (-) is used on the object.
__round(self)    #Called when the round operator (~) is used on the object.
__bitand(self, Number)    #Called when the bitand operator (&&) is used on the object.
__bitor(self, Number)    #Called when the bitor operator (||) is used on the object.
__bitxor(self, Number)    #Called when the bitxor operator (^^) is used on the object.
__bitnot(self)    #Called when the bitnot operator (~~) is used on the object.
__bitlshift(self, Number)    #Called when the bitlshift operator (<<) is used on the object.
__bitrshift(self, Number)    #Called when the bitrshift operator (>>) is used on the object.
__bitzrshift(self, Number)    #Called when the bitzrshift operator (&>) is used on the object.
```
***
# Examples
```
set Object = {
	Number = 1,
	__add = func(self,Number){
		send self.Number + Number;
	}
}

log(Object + 2) #3
```