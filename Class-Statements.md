This page will cover class statements, which are used in the class statement.

# Notes
* There must always be a function inside the class called "construct", as it will be called when using the `new` operator to create the class.
* Classes have support for advanced object methods.
* When extending a class, inside the "construct" function there will be a variable called "super", and when called it will call the parent class's construct function with the provided arguments. The first argument will always be the current class.
***
# Types
***
### set
```
set <Variable Name> = <Expression>
```
### const
```
const <Variable Name> = <Expression>
```
### undefined
```
undefined <Variable Name>
```
### func
```
func <Variable Name> ( <...Parameters> ) {
    <Code>
}
```
### method
The `method` statement differs from the `func` statement in the sense that it's mainly used for self-calling. The first parameter of the method will always be the class calling it. The first parameter is pre-defined and named "self".
```
method <Variable Name> ( <...Parameters> ) {
    <Code>
}
```
### private
The `private` statement is a special statement which allows you to use any of the other class statements in front of it. This will make the specific property in the class private, so only the class functions can access it.
```
private <Class Statement>
```
***
# Examples
Private Properties Example
```
class Test {
	private undefined Name
	private method construct(Name = "Class Name"){
		self.Name = Name;
	}
	method GetName(){
		send self.Name;
	}
}

set MyClass = new Test("My Class");

log(MyClass::GetName(),MyClass.Name); #My Class,undefined
```
Extending Class Example
```
class Animal {
	undefined Name
	private method construct(Name = "Animal"){
		self.Name = Name;
	}
}

class Dog extends Animal {
	private method construct(Name){
		super(Name);
	}
	method Bark(){
		log(`{self.Name} Barks!`);
	}
}

const Spots = new Dog("Spots");
Spots::Bark();
```