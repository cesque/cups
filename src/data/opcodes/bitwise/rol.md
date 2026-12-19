---
value: 5007
code: rol
name: Rotate Left
category: bitwise
description: Set A to B rotated left by C bits
operands:
    - type: integer
      write: true
    - type: integer
      write: false
    - type: integer
      write: false
---

Bits shifted off the left end are inserted on the right. Rotation is performed across the full [word](/terminology) width of the running architecture.
