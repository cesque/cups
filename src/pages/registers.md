---
layout: ../layouts/Layout.astro
---

# Registers & Flags

CUPS architecture has 8 registers; 4 general purpose registers (A, B, X and Y) and 3 special-purpose flags (ZR, SR and IR) and a Program Counter register (PC). Information about the flags is available at [Flags](/flags).

The standardised order for register representation is A -> B -> X -> Y -> PC, which is important for instructions such as [gssr](/opcodes/global-stack/gssr).

## General purpose registers

The general purpose registers in CUPS are A, B, X and Y. Typically, the A register is treated as clobberable as many instructions set A to the value of their output. All of the registers are number-type.

## Program counter

PC is the program counter, which stores the current address being executed.

PC is stack-type; the top-most number in the stack is the current PC and entries below that are static. This means that pushing a number to PC is equivalent to a 'jump' and popping PC is equivalent to a 'return' - in fact, [call](/opcodes/call) and [return](/opcodes/return) do just this.
