This page covers the types of data in XBS

# Expressional Data
***
## Strings

### Basic
Strings in XBS consist of specific tokens surrounding text. 
```
"<Text Here>"
'<Text Here>'
```

### Expressional
Expressional Strings in XBS allow for expressions inside of strings.
```
`<Text | {<Expression>}>`
```
Example:
```
`{1+1} = 2`
```
***
## Numbers

### Basic
This is self-explanatory, as everyone should know how to use numbers.

### Scientific Notation
XBS allows for scientific notation. This allows you to create bigger numbers easily.
```
1e+3    #1000
1e3     #1000
1.2e+3  #1200
1.2e-2  #0.012
```
***
## Lists

### Arrays
Arrays are lists of any datatype with numbered keys.
```
[ <Expression>, ... ]
```
Example:
```
[ 1, "Hello, world!", true ]
```

### Objects
Objects are custom objects which allow for named keys and values.
```
{ <Identifier | Constant | [<Expression>]> = <Expression>, ... }
```
Example:
```
{
    Value1="Hello, world!",
    "Value2"=true,
    ["Value"+"3"]=3.14
}
```
***
## Booleans
Booleans are basically just 1s and 0s, `true` being 1, and `false` being 0. Due to how JavaScript works with booleans, `true==1` is true, and `false==0` is true.