---
layout: ../layouts/Layout.astro
---

# Flags

CUPS has 3 flag registers: ZR, SR and IR.

| Name | Mnemonic | Purpose |
| --- | --- | --- |
| Zero flag | ZR | Set to 1 when an operator results in a 0 |
| Sign flag | SR | Set to 1 when an operator results in a positive number. Set to 0 when an operator results in a 0. Set to -1 when an operator results in a negative number |
| Interrupt flag | Controls whether hardware interrupts are handled by interrupt handlers (if 1) or ignored (if 0) |

All of the flags are number-type. The standardised order for flag representation is ZR -> SR -> IR, which is important for instructions such as [gssf](/opcodes/global-stack/gssf).

Information on the 5 non-flag registers in CUPS is available at [Registers](/registers).
