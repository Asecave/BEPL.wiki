This is the documentation for the version of BEPL that uses expressions, so the code is more readable. It aims for bigger programs.

# Comments
Used for code documentation.
```
# Comment
```
Comments are defined by a leading `#`. Everything after that will be ignored.

# Class
A class has a total storage of 256 bytes. You can address 256 different classes with the `class` command. A class is defined with square brackets:
```
[ClassName]
...code inside class...
```
A class ends either when a new class is defined or the file ends.

## Class Command
Jump to a different class. Variables from a different class cannot be accessed. You have to store them in registers first.
```
class <ClassName>
```

# Variables
A variable can store a number (from -128 to 127) or an ASCII character.
```
var <variableName> = <value (number or character)>
```
Variables can be used by different commands.

# Arithmetic
There are four different basic arithmetic commands:
- add
- subtract
- increment
- decrement

The ALU can only perform these, and therefore other operations require a loop and are less efficient.
```python
sum = summandA + summandB # the sum of summandA and summandB is stored in sum.
difference = minuend - subtrahend # same for subtraction
value++ # value gets increased by 1
value-- # value gets decreades by 1
```
**Constants** are also allowed, for example:

`y = x + 5`

There is no difference in performance.

# Jumping
A destination for the jump can be set by starting with a `:` followed by a name. Jumping is performed with the `goto` command.
```batch
goto location # jumps from here

:location # to here
```

# Conditions
```java
if (valueA [</=/>] valueB) {
...
} else {
...
}
```