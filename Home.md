This wiki is outdated, as the XBS rewrite has new features and the internal components have changed. A rewrite will be on the way soon or is already currently happening.

XBS Programming Language Wiki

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
### Running XBS Script Element
Running XBS using a script element in HTML
### JS:
```js
const XBSElements = document.querySelectorAll("script[language=xbs]");

async function RunCode(Code,Lib){
	Lib=Lib||Library.Standard;
    try{XBS.Run(Code,Lib)}catch(e){document.write(e)}
}

XBSElements.forEach(v=>RunCode(v.innerHTML));
```
### HTML:
```html
<script language="xbs">
set x = true;
log("Hello, world!");
</script>
```
***
# Notes
* To see the documentation for the language, see the XBS Language & Expressions page.
* This documentation is not finished yet, and I'll be making much of this easier to understand.
***
# Future of XBS
* I will plan on expanding the `Library` global to allow easier use and creation of a custom XBS environment. This includes methods for all datatypes, instead of using the already existing methods from the parent language.
* A more easy-to-understand wiki for the structure of XBS. Currently, you must be skilled to use XBS.
***
# Information
* XBS on Rosetta Code: [XBS on Rosetta Code](https://www.rosettacode.org/wiki/Category:XBS)
* Public Code Editor: [XBS Code Editor](https://js.do/FIREYAUTO/xbscodeeditor)