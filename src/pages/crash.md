---
layout: ../layouts/Layout.astro
---

# Crash

Some behaviours will cause a crash in the running program. In the future potentially we will be able to have an interrupt handle these (somewhat) gracefully but until then, implementors should just crash when this happens. Division by zero is one such example.
