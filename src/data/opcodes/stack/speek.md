---
value: 6003
code: speek
name: Peek
category: stack
description: Set A to the value at index B of stack C
operands:
    - type: integer
      write: true
    - type: integer
      write: false
    - type: stack
      write: false
---

Index 0 is the first/top element of the stack. If B is negative or not less than the length of C, [crash](/crash).
