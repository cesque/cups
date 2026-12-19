---
value: 5004
code: lsl
name: Logical Shift Left
category: bitwise
description: Set A to B shifted left by C bits, filling empty bits with 0
operands:
    - type: integer
      write: true
    - type: integer
      write: false
    - type: integer
      write: false
---

Bits shifted off the left end are discarded. Empty bits on the right are filled with 0.
