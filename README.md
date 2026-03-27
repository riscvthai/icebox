# icebox

**RISC-V instruction format validator** — slot fields into the correct positions, wrong type rejected.

*Status: prototype now exists and is deployable*

\---

## What it will do

Six format grids — R, I, S, B, U, J — each with labeled slots. Player drags instruction field tiles (opcode, rd, rs1, rs2, imm, funct3, funct7) into the correct slot for each format. Wrong field type gets a shake and a reject. Right field snaps in.

Teaches: the six RISC-V base instruction formats, which fields belong where, and the constraints each format imposes — not by memorizing bit positions, but by feeling the shape of the encoding.

## How it differs from fridge

||fridge|icebox|
|-|-|-|
|Mode|free-form poetry — drag anywhere|structured — slots enforce format rules|
|Goal|creative exploration|format validation|
|Feedback|decode button at end|immediate reject on wrong field type|
|Metaphor|fridge door magnets|fridge with ice maker — the ISA is the ice maker|

Both share the same tile library and color coding. Same aesthetic, different constraints.

## Planned mechanic

* Six format rows displayed as slot grids
* Tile tray of field magnets: opcode, rd, rs1, rs2, imm\[x], funct3, funct7
* Drop a tile in the wrong slot → shake animation, reject
* Drop correct tile → snap, slot fills
* Complete a format row → highlight, score
* Validate button → check all rows, show what's missing

## Design note

Per A.Waterman: avoid encouraging memorization of opcode values or field bit positions. The icebox teaches *format structure and field relationships*, not raw encodings. Tiles show semantic labels (rd, rs1, imm\[11:0]) not bit patterns.

## Files

```
index.html      ← game (not yet built)
README.md
```

## Status

* \[x] Concept defined
* \[x] Prototype explored (early fridge/icebox split, Mar 2026)
* \[ ] Full implementation built
* \[ ] Classroom-tested

## Related

* https://github.com/riscvthai/fridge — free-form companion game
* https://github.com/riscvthai/games — full suite index
* https://riscvthai.org — Thai RISC-V educational resource

## License

MIT. Fork freely.
