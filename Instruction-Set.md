# Instruction Set

All arguments are **Numeric** type.

## Index

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Arithmetical Instructions](#arithmetical-instructions)
  - [Addition](#addition)
  - [Subtraction](#subtraction)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Arithmetical Instructions

### Addition

`Beee <i1> <i2> := memory[i1] = memory[i2] + memory[i1]`

### Subtraction

`beee <i1> <i2> := memory[i1] = memory[i2] - memory[i1]`

### Moltiplication

`BeeE <i1> <i2> := memory[i1] = memory[i2] * memory[i1]`

### Division

`beeE <i1> <i2> := memory[i1] = memory[i2] / memory[i1]`

## Memory Access Instructions

### Write in memory

`BEEE <i1> <num> := memory[i1] = num`

### Read from memory

`bEEE <i1> <i2> := memory[i1] = memory[i2]`

## Stack Access Instructions

### Push on Stack

`BBBB <i1> := stack.push(memory[i1])`

### POP from Stack

`bBBB <i1> := memory[i1] = stack.pop()`

## Logical Instructions

### Compare

`BEeE <i1> <i2> :=` Compares `memory[i1]` with `memory[i2]` and sets flags

### Jump

`bEeE <flagCode> <line> :=` if the checked flag is true the program jump to line `<line>`

## Standard I/O

### Standard Output

`EEEE <mode> <i1> :=` outputs `memory[i1]` with standard output using mode `<mode>`