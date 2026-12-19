---
value: 5008
code: ror
name: Rotate Right
category: bitwise
description: Set A to B rotated right by C bits
operands:
    - type: integer
      write: true
    - type: integer
      write: false
    - type: integer
      write: false
---

Bits shifted off the right end are inserted on the left. Rotation is performed across the full [word](/terminology) width of the running architecture.
