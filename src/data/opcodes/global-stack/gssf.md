---
value: 3006
code: gssf
name: Store Flags to Global Stack
category: global-stack
description: Pushes a stack of all flag registers to the Global Stack
operands: []
---

Each flag is treated as a number for the purpose of this instruction. This means this instruction takes only the top word of each flag register and constructs a new stack out of those.

For more information, see [Flags](/flags).
