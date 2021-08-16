# XBS Documentation
### XBS Global
```js
/*
XBS.Run
Code: String
Library: Library Object
Settings: Object -> {PrintCode:<bool>,PrintAST:<bool>}
*/
XBS.Run(Code,Library,Settings)

/*
XBS.Tokenize
Code: String
*/
XBS.Tokenize(Code)

/*
XBS.Parse
Code: String
*/
XBS.Parse(Code)
```
### Library Global
```js
/*
Library.Standard: Object
Standard library
*/
Library.Standard

/*
Library.New
Globals: Object
*/
Library.New(Globals);
```
### Example
```js
const Code = `log("Hello");`
XBS.Run(Code,Library.Standard,{
    PrintCode:true,
    PrintAST:false,
});
```
***
# Notes
* To see the documentation for the language, see the XBS Language & Expressions page.
* This documentation is not finished yet, and I'll be making much of this easier to understand.