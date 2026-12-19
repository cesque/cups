---
value: 6001
code: spop
name: Pop
category: stack
description: Pop a word from stack B into A
operands:
    - type: integer
      write: true
    - type: stack
      write: true
---

If B is empty, [crash](/crash).
