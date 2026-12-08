---
name: easyeda-schematic-fanout
description: >-
  Use when placing EasyEDA Pro / 立创EDA schematic parts via Bridge and fanning
  every pin out with a short wire to a net flag (power/GND) or net port
  (signals).
license: MIT
compatibility: Requires easyeda-api skill and running bridge server
metadata:
  version: 1.2.0
---
# EasyEDA Schematic Component Placement & Net Fanout

Source: official [easyeda-enhanced-schematic-skill](https://github.com/easyeda/easyeda-enhanced-schematic-skill). Requires [easyeda-api](sand-workflow:easyeda-api) + running bridge (49620–49629).

## Goal
Place LCSC parts with spacing, then fan **every** pin to a netflag/netport with a **short wire** (~10 units along pin rotation). Result is readable stubs ready for further routing — not floating parts.

## Steps
1. Batch-fetch devices: `eda.lib_Device.getByLcscIds(ids, undefined, true)`. `otherProperty` keys must be **English**.
2. Optional module boxes: `sch_PrimitiveRectangle.create` then place parts inside. **Y increases upward**; rectangle `topLeftY` is the visual top.
3. Place: `sch_PrimitiveComponent.create` → `toAsync()` → `setState_Designator` → `done()`.
4. Read pin tips: `getAllPinsByPrimitiveId` → `getState_X/Y/PinNumber/PinName/Rotation`.
5. Assign nets: power → `createNetFlag("Power"|"Ground", ...)`; signals → `createNetPort("BI", ...)`.
6. Offset flag 10 units in pin direction; wire `[pinX,pinY, flagX,flagY]` (optionally with net name).
7. Batch many creates in **one** `/execute` call; large JSON via `-d @file`.

## Pitfalls
- Text align enums not in bridge context — use numeric align modes.
- `getAll()` includes netports/flags with **null designator**.
- Deleting a part does **not** delete its wires/flags — clean orphans.
- Wire geometry is `.line` / `getState_Line()`, not `getState_Coordinates()`.

## After fanout
Run [立创原理图质量](sand-workflow:skill-1791562670126) Post-edit gate + [easyeda-netlist-verify](sand-workflow:easyeda-netlist-verify) geometric check before claiming done.
