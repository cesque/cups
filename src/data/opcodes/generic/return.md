---
value: 5
code: return
name: Return
category: generic
description: Pop PC
operands: []
---

Mostly for use with [call](/opcodes/call), but the call stack can also be manually manipulated.

If PC is an empty stack after this instruction, [crash](crash).

Unlike other `pop` instructions, A remains unchanged.
