---
layout: ../layouts/Layout.astro
---

# Architecture

The memory space in CUPS consists of an array of memory address, each containing its own unbounded stack of words (signed integers). The memory space size is functionally bounded by its addressable area, which is equivalent to a word's bit depth (which is dependent on where it is running). This area contains both code and data.

Each instruction consists of an operator and some amount of operands, the number of which is operator specific. In memory, an operator is represented as a single memory address containing a stack of the operator ID, followed by an addressing mode ID (1, 2, 3 or 4) for each operand. Operands are stored in the subsequent memory addresses; each operator has a fixed arity so the number of operands is known. See [Addressing Modes](/addressing-modes) for the specific values required for the addressing modes and also for referencing registers/flags.

