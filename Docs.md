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
Classes can be a maximum of 256 bytes long. You can have up to 256 different classes. The First class in the file will be executed first when you start the program. This is the main class.\
You can define multiple classes by just starting a new class under the closing bracket of the previous class.\
Between the brackets comes your code.

## Syntax: Comments
Comments start with a `#`. Everything behind this character will be ignored.

## Syntax: Binary Code
There are different types of bytes:
- Instruction: Prefix `i`.
- Address: Prefix `a`.
- Number: Prefix `n`.
- Character: Prefix `c`.

### Examples
**Instruction:**
```
i00010100
a00001010
# Store the content of register `C` in memory position `10`.
```

## Syntax: Instructions
Instructions are allowed in multiple forms:
- Binary
- Word
- Expression

Instructions may have the following parameters:
- `Variable`: Self explaining.
- `Register`: one of the CPUs Registers. Can be `A`, `B`, `C` or `D`.
- `Flags`: Can be `<`, `>` or `=`.

**Binary** instructions always start with an `i`. Every `r` represents a register bit. Every `f` represents a flag bit. Every `x` is arbitrary.

### Instruction: LOAD
Loads a byte from memory into a given register.
```
i0000rrxx;
axxxxxxxx;

LOAD(V, R);
```
The LOAD Instruction has two parameters:
- V: `Variable` that should be loaded.
- R: `Register` where the value of the variable should be put in.

### Instruction: STORE
Stores a byte from a given register into memory.
```
i0001rrxx;
axxxxxxxx;

STORE(R, V);
```
- R: `Register` that should be stored in the memory.
- V: `Variable` where the value should be stored.

### Instruction: ADD
Adds the values of two given registers.
```
i0010rrrr;
i0111rrxx;  # See RESULT instruction

ADD(R, R, R);
```
- R: `Register` with the first addend.
- R: `Register` with the second addend.
- R: `Register` where the sum should be stored.

### Instruction: SUB
Subtracts the values of two given registers.
```
i0011rrrr;
i0111rrxx;  # See RESULT Instruction

SUB(R, R, R);
```
- R: `Register` with the subtrahend.
- R: `Register` with the minuend.
- R: `Register` where the difference should be stored.

### Instruction: INC
Increases the value of a given register by 1.
```
i0100rrxx;

INC(R);
```
- R: `Register` whose value should be increased

### Instruction: DEC
Decreases the value of a given register by 1.
```
i0101rrxx;

DEC(R);
```
- R: `Register` whose value should be decreased.

### Instruction: _COMPARE (binary only)_
Compares the values of two given registers.
```
i0110rrrr;
i1011rrff;  # See IF Instruction
```

### Instruction: _RESULT (binary only)_
Determines where the result of the ADD or SUB instruction should be stored. This instruction can only be written directly after an ADD or SUB instruction.
```
i0111rrxx;
```

### Instruction: IN
Loads a byte from the input component into a given register.
```
i1000rrxx;

IN(R);
```
R: `Register` where the input should be stored.

### Instruction: OUT
Writes a byte from a given register into the output component.
```
i1001rrxx;

OUT(R);
```
R: `Register` which byte should be written.

### Instruction: JUMP
Changes the position in memory to the address stored in a given register.
```
i1010rrxx;

JUMP(R);
```
R: `Register` where the new memory address is stored in.

### Instruction: IF
Jumps to an address stored in a given register, depending on whether the result of the comparison matches the flags. In binary, this instruction can only be written directly after an COMPARE instruction.
```
i0110rrrr;  # See COMPARE instruction
i1011rrff;

IF(R, F, R);
```
R: `Register` with the first value which should be compared.
F: `Flags` determining when the jump should be triggered.
R: `Register` with the second value which should be compared.

### Instruction: CLASS
Changes the class address to an address stored in a given register. A class is a different location in memory, each with 256 bytes of space. There are 256 cell addresses, so the maximum program size is about 32kib. Note that a different class is like a new program. Transferring values from one class to another is only possible by storing them in registers first.
```
i1100rrxx;

CLASS(R);
```
R: `Register` with the new class address.

### Instruction: HALT
Stops the clock. This instruction is irreversible by code.
```
i1101xxxx;

HALT;
```