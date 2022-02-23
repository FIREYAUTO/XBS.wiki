> Note: This page is not finished. There are plans to add information for every type of statement in XBS, as well as finishing up with adding the rest of the statements.

Statements are chunks of code that lay the foundation for expressions and other operations.

# Flow Control
***
## Conditional Statements

### If Statement

```
if ( <Exression> ) {
    <Code>
} elif ( <Expression> ) {
    <Code>
} else {
    <Code>
}
```

### As Statement

```
as <Expression> {
    <Code>
}
```

### Switch Statement

```
switch <Expression> {
    case <Expression> {
        <Code>
    } case <Expression> {
        <Code>
    } def {
        <Code>
    }
}
```

### Try Statement

```
try {
    <Code>
} catch ( <Variable Name> ) {
    <Code>
} finally {
    <Code>
}
```

***
## Loops

### For Loop

```
for ( <Variable Declaration> ; <Condition> ; <Variable Increment> ) {
    <Code>
}
```

### Foreach Loop

```
foreach ( <Variable Names> <as|of|in> <Expression> ) {
    <Code>
}
```

### While Loop

```
while ( <Expression> ) {
    <Code>
}
```

### Repeat Loop

```
repeat <Number> as <Variable Name> {
    <Code>
}
```

***
## Stack Manipulators

### Send Statement

```
send <Expression>
```

### Stop Statement

```
stop
```

### Continue Statement

```
continue
```

### Exit Statement

```
exit
```

***
# Variables
***
## Declaration

### Set

```
set <Variable Name> = <Expression>
```

### Const

```
const <Variable Name> = <Expression>
```

### Upvar

```
upvar <Variable Name> = <Expression>
```

### Functions

```
func <Variable Name> ( <Name> = <Expression>, ... ) {
    <Code>
}
```

### Define

```
define <Variable Name> {
    <Code>
}
```

### Class

```
class <Variable Name> {
    <Class Statements>
}
```

### Destruct

```
destruct [ <Variable Name>, ... ] <Expression>
```
***
# Others
***
### Chunk Statement

```
chunk {
    <Code>
}
```

### Using Statement

```
using <Expression> exclude [ <Variable Name>, ... ] {
    <Code>
}
```

### StackUp Statement

```
stackup {
    <Code>
}
```