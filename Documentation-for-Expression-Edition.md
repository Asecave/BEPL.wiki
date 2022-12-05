This is the documentation for the version of BEPL that uses expressions, so the code is more readable. It aims for bigger programs.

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

