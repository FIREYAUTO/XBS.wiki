# Versions
> This page will go over the versions of XBS, and only the Typed XBS branch.

### Version Help
To understand the version format, read below:

> The last number in the version format represents minor updates, like adding keywords or fixing bugs. The second to last number represents updates with more than a couple of features. The second number represents bigger updates, like major changes to some of the components to XBS. The first number represents changes to the entire language, like an entirely different system to run XBS.

Versions in XBS can be updated as the same version for a couple of days, but after awhile the version number will be changed.
***
# Note
This page will be wiped once I rewrite the wiki for the new XBS language
***
# Version 0.0.1.10
Added:
> \+ Added a new operator called a pipe operator `|>`. It's very useful for performing multiple expressions with the same inputs.

> \+ Added a new operator called an expressional pipe operator `<|`, it's basically used for the same things as the pipe operator except it uses expressions instead of complex expressions.

Removed:
> \- Nothing

Fixed:
> \~ Fixed an issue with if statements again, apparently if the condition was not true and some other checks failed, it wouldn't jump back to the previous token. This is fixed now, and if statements and anything after should function properly now.
***
# Version 0.0.1.9
Added:
> \+ Added a new `exit` keyword. Allows you to exit the current stack, but doesn't take any parameters.

> \+ Added a new syntax for the `as` keyword. Check the Keyword page for more information.

> \+ Added some new array methods. `append`, `prepend`, `delete`. Will be working on a page that will go into detail on all of the globals.

> \+ Added a new operator, `//` floor division. Basically just `math.floor(a/b)`. Has an advanced object method `__fdiv`.

Removed:
> \- Nothing

Fixed:
> \~ Attempted to fix skipping if statements.

> \~ Fixed an issue with the round operator `~`, this would previously error: `~(10/3)`.
***
# Version 0.0.1.8
Added:
> \+ `continue` keyword which allows you to skip an iteration of a loop.

> \+ `each` keyword which is identical to `foreach(k,v as {}){}` loops.

> \+ `lockvar` keyword, which can force a variable to be a constant.

> \+ Range syntax `..`, which allows you to create an array between a range of numbers. Example: `1..5`

> \+ Added a new way to declare variables. This is a special way, it allows you to declare variables in the upper block. Uses the `upvar` keyword.

Removed:
> \- Made is so the `define` keyword no longer needs an `as` after a variable name. This is completely optional by the way.

Fixed:
> \~ Fixed expressional string expressions not working with whitespace characters. If you run into any new issues please let me know.

> \~ Fixed a major issue that has been in the language since it was made. CondState (every interpreted block of code except for functions and the main stack) wouldn't stop upper CondStates if you returned, broke a loop, or continued a loop iteration. This is now fixed; if you run into any issues please tell me.
***
# Version 0.0.1.7
Added:
> \+ New type of string, an `expression string`. Allows you to easily make a string with expressions inside of it. Check the **Expressions** page to see how to use this new feature.

> \+ Added a new math function called `nround`, allows you to round a number to a given decimal place. `math.nround(10.1234,2)`

Removed:
> \- Nothing

Fixed:
> \~ Fixed a major issue with for number loops. Previously if the starting value was equal to the ending value, the loop would run forever. This was simply because of a comparison operator being incorrect.
***
# Version 0.0.1.6
Added:
> \+ New feature for long comments, allows you to create custom syntax with-in the code. This feature will not be documented as it's mainly used for development.

> \+ The `define` keyword can now be used as an expression, so you can do stuff like: `set x = define{log("Hello, world!")};<<x;`

Removed:
> \- Nothing

Fixed:
> \~ Nothing
***
# Version 0.0.1.5
Added:
> \+ Internal manipulation with self-call token `::`. See the **Internal Manipulation** page for more information.

> \+ Added a new keyword `istype`, see the **XBS Language** page for more information

Removed:
> \- Nothing

Fixed:
> \~ An expressional parsing issues with lineend tokens `;` and comma tokens `,`. Any type of expression won't be parsed if those two tokens are the current token.

> \~ Fixed an issue with numerical token parsing. Previously you couldn't do things like `1e+3` or `1.2e-3`, but now you can. If this causes any big issues let me know.
***
# Version 0.0.1.4
Added:
> \+ Nothing

Removed:
> \- Nothing

Fixed:
> \~ Temporary patch for advanced object properties, previously selfcalling wouldn't work with __index. It should now. In the future advanced object properties will be remade completely so they work correctly all the time.
***
# Version 0.0.1.3
Added:
> \+ DefineBlock class for define statements. Using the placement operator `<<` requires you to use an instance of the DefineBlock class; aka `define <Name> as {<Code>}`

Removed:
> \- Define statement object (see first addition to version)

Fixed:
> \~ Nothing
***
# Version 0.0.1.2
Added:
> \+ New `try` statement. Allows errors to be sent to the `catch` statement after.

> \+ Added a percent of operator `%%`. Example: 50 % of 1, `50%%1`

> \+ Added a new keyword `define`. A `define` statement is similar to the `chunk` statement but it's used for more portability.

> \+ Added a new operator `<<` (Placement Operator) which is used to run `define` statements.

Removed:
> \- Nothing

Fixed:
> \~ Fixed a parsing issue with the ACP Operator `=>`, it would skip over line-end tokens which would break a lot. It was previously implemented for the `?` operator, and now the `?` operator only skips line-ends.

> \~ Fixed an issue that was never fixed. You can now index things with keyword names as well as set keyword names in objects. `Object.set` previously wouldn't work, but now it should work as intended (This is only an example).

> \~ Fixed an issue with complex expression parsing. Complex expressions will **NOT** be parsed now if the current token is a line-end `;` or comma `,`.
***
# Version 0.0.1.1
Added:
> \+ Entirely new tokenizer which is much better than the previous one. Escape characters in strings are better as a result of this. If you experience any new issues please report them to me.

> \+ Added vararg syntax for function parameters and an unpack syntax for unpacking arrays.

> \+ Added a new operator `=>` which allows for advanced chunk parsing. See the **Typed XBS** page for more info.

> \+ Added a new keyword `chunk` for parsing a block of code separately from another without any conditional statements.

> \+ Added an `exclude` keyword, which is used in the `using` statement to exclude a specific variable name from the target.

Removed:
> \- Old tokenizer

Fixed:
> \~ Fixed an issue with a `()` expression in type checking

> \~ Fixed an another issue with expressional parsing
***
# Version 0.0.1.0
Added:
> \+ An entirely new type checking system which supports type unions, type concats, and custom types. See the **Typed XBS** page for more information.

Removed:
> \- Old type checking system

Fixed:
> \~ Nothing
***
# Version 0.0.0.3
Added:
> \+ Bitwise operators `&&` and, `||` or, `^^` xor, `~~` not, `<<` zero fill left shift, `>>` zero fill right shift, `&>` signed right shift.

> \+ Custom `math` global inside the `library.js` file

Removed:
> \- `foreach` keyword with two variable names **must** include an `as` keyword now. This was an old XBS feature that never got removed until now.

Fixed:
> \~ Fixed an expressional issue with Identifiers, if you have one identifier in front of another it should now error. This change may be reverted if some code stops working in the future.
***
# Version 0.0.0.2
Added:
> \+ `repeat` keyword to loop a block of code a given amount of times easily.

Removed:
> \- Nothing

Fixed:
> \~ (Post-Release Fix) Fixed repeat loop expressional parsing. The number the repeat loop used to loop through wasn't interpreted at all so any expression wouldn't work.

> \~ (Post-Release Fix) Fixed string tokenization. Escape characters should work properly now.

# Version 0.0.0.1 (First recorded version)
Added:
> \+ `in` keyword has expanded features now. You can do something like `"he" in "hello"` and `"hi" in ["hi"]` and `"hi" in {hi="works"}`. This will return a boolean.

> \+ Added `const` variables, they are constants and cannot be changed.

> \+ Added `++` and `--` operators. Used to increment and decrement numbers by 1.

Removed:

> \- Nothing

Fixed:

> \~ User-defined classes now support `isa` check with extended classes.

> \~ Fixed an expressional parsing bug with `()`.

***
More soon...