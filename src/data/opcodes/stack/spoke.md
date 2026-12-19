---
value: 6004
code: spoke
name: Poke
category: stack
description: Set the value at index B of stack A to C
operands:
    - type: stack
      write: true
    - type: integer
      write: false
    - type: integer
      write: false
---

Index 0 is the first/top element of the stack. C is treated as an integer, so only its first/top word is written. If B is negative or not less than the length of A, [crash](/crash).
