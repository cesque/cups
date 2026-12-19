---
value: 5006
code: asr
name: Arithmetic Shift Right
category: bitwise
description: Set A to B shifted right by C bits, filling empty bits with the leftmost bit
operands:
    - type: integer
      write: true
    - type: integer
      write: false
    - type: integer
      write: false
---

Bits shifted off the right end are discarded. Empty bits on the left are filled with the leftmost bit of B (the sign bit).
