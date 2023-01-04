This page will go over the various versions of XBS.

# Versions
***
## XBS 1.3
**Added**
>* New type checking additions. You can specify a function return type `():<Type Expression>` in a type expression. You can make type templates now. More details about both in the type system page.

**Fixed**
>* Nothing

**Removed**
>* Nothing

***
## XBS 1.2
**Added**
>* `locktype` statement
>* `vartype` statement
>* XBS closures for extended language features in the standard library and more.
>* `let` statement, which is just an alternative to the `set` statement.

**Fixed**
>* Nothing

**Removed**
>* Nothing

***
## XBS 1.1
**Added**
>* IsNull Operator `??`, and the IsNull-Assignment Operator `??=`.
>* `GetType` has custom types now. Example: `defineobject`.

**Fixed**
>* Type-checking would previously say "on line undefined at index undefined" when erroring, this is fixed now.
>* Improved token recognition in errors
>* Improved `IState` internals for data propagation
>* Improved the `TransferVariable` function for `IState` class.
>* Issue where it would error if an advanced object method was attempted on `null`.
>* Fixed tokenizer issue with token matching.

**Removed**
>* Nothing

## XBS 1.05
**Added**
>* Decimal numbers can start with `.<Number>`, which is equivalent to `0.<Number>`.
>* `<const>` can be used inside an object for keys to declare them as constants in the object. Example: `{ pi <const>: number = 3.14 }`.
>* New syntax for setting indexes in objects/anything. You can declare them as constants or with types by doing `<const>` or `<settype <Type>>`. Example: `Test.Name <settype string> = "Name Here"`.

**Fixed**
>* Comma expressions have been fixed. They were previously parsed before the complex expression in the ParseExpression function for the AST, this is changed now. This fix could be reverted if any major issues occur with existing XBS code.
>* Fixed some number parsing with expressional strings.
>* The advanced object methods `__index` and `__setindex` will ignore private properties in classes.
>* Class statements can end with a `;` now to prevent issues like identifier error after complex expression.
>* Expression lists (arrays, calling functions, ect) can have an additional comma, previously it would error if there was one before the ending token. `[1,2,3,]` works now.
>* Define states now inherit the current state, allowing you to manipulate the state calling the define state.

**Removed**
>* Nothing

***
## XBS 1.0
This is the first version of the XBS rewrite, so the information below will go over language changes from old XBS.

```diff
+ hi
```
**Added**
>* New for loop syntax
>* Types for `foreach` & `each` loop variables
>* New type check operator `:=`
>* Optional variable name for epipe operator `<|{<Variable Name>}`
>* New class statement syntax
>* Function parameters & destruct variable names can be defined as constants using `<const>`
>* Index range operator `:`; see the expressions page for more information
>* Type support for global settings.
>* Ternary statement syntax change `<Expression> ? <Expression> : <Expression>`
>* New `stackup` statement; see statements page for more information

**Fixed**
>* Nothing

**Removed**
>* `istype` statement
>* Comment language extending syntax