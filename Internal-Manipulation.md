# Internal Manipulation
> This is a `Typed XBS` feature
***
In XBS, expressional parsing is very important. But, there are some differences in how expressions are parsed. Currently, there are three types of expressions:
* Basic Expressions
* Special Expresions
* Complex Expressions
***
### Basic Expressions
Basic expressions are the beginning of an expression. For example, an array. After a basic expression is chosen, if there is no return happened after the expression, a special expression is started, so it can finish and find expressions after itself.
***
### Special Expressions
Special expressions are expressions like indexing, self-calling, calling, and math operations like adding and subtracting. Special expressions are formed into complex expressions if no return is provided, so it can finally finish an expression.
***
### Complex Expressions
***
Oddly enough, complex expressions were added to allow for some kind of expressional parsing priority. Although there really is no real priority for individual expressions, this is the only boundary that exists. In the future, this will be changed though. Complex expressions are things like conditional operators.
***
# Internal Manipulation
Onto the main point of this page, internal manipulation. Using the self-call token `::`, you can use specific operations which are used internally. The reason this is possible is because of basic expressions to special expressions. Internal operations require an array after them, it basically serves as the parameters used in the operation.
### Internal Operations
```
::move[<Number>]; #Will move the position in XBS code by the number. This can have very weird effects, like infinite loops which cannot be fixed normally.
::gv[<Variable Name>]; #Will return the variable with the given name, may not always work properly.
```
Example:
```
func Test(a,b){
	(a==b)|::move[1]; #Moving one should only stop at the "send \"Yes\""? Wrong, at the end of a loop it will move to the next token.
	send "Yes";
	send "No";
}

log(Test(1,1));
log(Test(2,1));
```