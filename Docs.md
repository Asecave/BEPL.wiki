# BEPL Docs
These are the docs for the BEPL Compiler and language.
## Syntax: Structures
### Structure: Class
Every Program starts with a class declaration:
```
Class {
```
'Class' is a name.
At the end of the class, set a closing bracket:
```
}
```
Classes can be a maximum of 256 bytes long. You can have up to 256 different classes. The First class in the file will be executed first when you start the program. This is the main class.
You can define multiple classes by just starting a new class under the closing bracket of the previous class.
Between the brackets comes your code.



## Syntax: Instructions
Instructions may have the following parameters:
- `Variable`: a Variable
- `Register`: one of the CPUs Registers. Can be `A`, `B`, `C` or `D`.
### Instruction: LOAD
```
LOAD(V, R);
```
The LOAD Instruction has two parameters:
- V: `Variable` that should be loaded.
- R: `Register` where the value of the variable should be put in.

### Instruction: STORE
```
STORE(R, V)
```
- R: `Register` that should be stored in the memory.
- V: `Variable` where the value should be stored.