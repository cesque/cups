---
value: 5005
code: lsr
name: Logical Shift Right
category: bitwise
description: Set A to B shifted right by C bits, filling empty bits with 0
operands:
    - type: integer
      write: true
    - type: integer
      write: false
    - type: integer
      write: false
---

Bits shifted off the right end are discarded. Empty bits on the left are filled with 0.
