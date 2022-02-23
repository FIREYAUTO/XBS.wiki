# Indexing
Indexing is how you can access items inside arrays and objects. It is one of the most important features in this language.
### Basic Indexing
```
<List>.<Identifier>
<List>[<Expression | Constant>]
```
Example:
```
set Hi = {
    Works = true;
}
log(Hi.Works)
log(Hi["Works"]);
```
### Setting Indexes
Setting indexes is a bit more confusing, as it requires you to use another token to actually perform it.
```
<List>:[<Expression | Constant>] or <Identifier> = <Expression>
```
Example:
```
set Hi = {
    Works = false;
}
Hi:Works = true;
log(Hi.Works);
Hi:["Works"] = 1;
log(Hi.Works)
```