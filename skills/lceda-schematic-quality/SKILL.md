---
name: 立创原理图质量
description: >-
  Use when drawing, editing, or reviewing 立创EDA / EasyEDA Pro schematics via
  Bridge—especially after messy AI draws, Arm pages, isolators/CAN, or before
  claiming schematic work done.
---
# 立创原理图质量（Bridge）

## When
Any EasyEDA Pro schematic create/edit/review via Bridge. Companions: [easyeda-api](sand-workflow:easyeda-api), [easyeda-schematic-fanout](sand-workflow:easyeda-schematic-fanout), [easyeda-netlist-verify](sand-workflow:easyeda-netlist-verify).

## Hard gate
**No template → no draw.** If the user has a hand-edited reference page (e.g. `01_Arm1_FR`), open it first and copy its geometry/style. Do not invent layout from scratch.

**After every edit, before saying done:** full checklist + local crop screenshot of the edited region.

## Official LCEDA rules (public docs)
Sources: [原理图设计规范](https://wiki.lceda.cn/zh-hans/design-production/pcb-design/schematic-guidance.html), [导线/网络](https://prodocs.lceda.cn/cn/schematic/place-wire/index.html), [PCB设计学习·原理图](https://wiki.lceda.cn/zh-hans/contest/e-contests/basic-training/pcb-design.html).

1. **Title block** — fill project/page/version/date/author; prefer A3/A4 printable pages.
2. **Modules** — rectangle frames + text labels per functional block; multi-page names must be clear; hierarchical top sheet shows block links.
3. **Decoupling** — place caps next to the IC power pins they serve (same relative placement as PCB intent).
4. **Unused pins** — place No-Connect markers; do not leave floating pins that fail ERC.
5. **Wires** — electrical only (not drawing lines). Prefer short stubs tip→wire→netflag. Wire name / netflag name / global net name must stay consistent. One net name per wire in strict mode; use short-jumper to join nets.
6. **Power/GND** — use dedicated Power / Ground **网络标识**, not random net-labels stacked on flags. Same net name = electrically connected across the sheet/project as intended.
7. **Net labels** — for signal nets to declutter; do not duplicate a Power/GND flag’s name with a second label beside it.
8. **Comments** — non-electrical text for purpose (去耦/储能/匹配); every decoupling cap needs a purpose comment.
9. **DRC/ERC** — run schematic check before claiming done; clear real errors; NC unused pins.

## User Arm style (overrides when conflict)
From hand-edited `01_Arm1_FR`:
- Tip → short stub → Power/GND netflag
- Caps **separated** (no tip-chained rows); both pads on flags; purpose comments
- Domains never cross: `+5V_FC`/`GND_FC` vs `VISO`/`GND2`
- Power/GND rotation: left of cap = **-90°**, right of cap = **90°**; Name nudged outward, no overlap with body/stub
- Prefer real Power/GND symbols over netport; `createNetFlag('Ground')` often hangs — use AnalogGround then retarget Symbol/Device, or clone an on-page Ground
- TXD series R; CAN terminator; motor 6P no VISO

## Bridge pitfalls
- Batch edits: few ops per `/execute` (~30s timeout)
- Always `await` Promise APIs; look up enums in easyeda-api `references/`
- Schematic units: **0.01 inch** (10 mil)
- Verify document is schematic page before SCH_* calls

## Mandatory self-check
- [ ] Opened user reference page first (if any)
- [ ] Caps separated, both pads on Power/GND flags, purpose comments
- [ ] No duplicate net name beside a Power/GND flag
- [ ] Rotations left=-90 / right=90; no Name/symbol/cap overlap
- [ ] Modules framed+labeled; unused pins NC; wire/netflag names consistent
- [ ] Schematic DRC clean of real errors
- [ ] Local screenshot of edited region before done
