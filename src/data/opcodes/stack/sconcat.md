---
value: 6005
code: sconcat
name: Concatenate
category: stack
description: Set A to the concatenation of stacks B and C
operands:
    - type: stack
      write: true
    - type: stack
      write: false
    - type: stack
      write: false
---

A is B followed by C. The first/top element of B remains the first/top element of A.
