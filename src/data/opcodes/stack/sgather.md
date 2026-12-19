---
value: 609
code: sgather
name: Gather
category: stack
description: Set A to a stack containing the elements of B at indices specified in C
operands:
    - type: stack
      write: true
    - type: stack
      write: false
    - type: stack
      write: false
---

Any indices outside of the length of B will cause a [crash](/crash).
