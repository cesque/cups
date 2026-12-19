---
value: 6000
code: spush
name: Push
category: stack
description: Push word B onto stack A
operands:
    - type: stack
      write: true
    - type: integer
      write: false
---

B is treated as an integer, so only its first/top word is pushed.
