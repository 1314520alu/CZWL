---
name: easyeda-netlist-verify
description: >-
  Use after any EasyEDA Pro / 立创EDA schematic edit to verify connectivity via
  geometric netlist (or GUI .tel export)—never trust the canvas or a bare API
  success.
---
# EasyEDA Pro — netlist-verified schematic edits

Source: [easyeda-pro-claude-skill](https://github.com/v0id-byte/easyeda-pro-claude-skill). Complements [easyeda-api](sand-workflow:easyeda-api).

## Prime directive
After every change, **verify connectivity in text/geometry** — not the screenshot, not a bare `success`.

Catches: virtual connections (port 1 px off pin), silent net merges, part-swap pin remaps.

## Workflow
1. Baseline connectivity dump (before).
2. Small scoped edit.
3. Re-dump and diff intended nets/pins.
4. Only then continue.

## Geometric netlister (preferred — `getNetlist()` often hangs)
Inside one `/execute`:
1. `sch_PrimitiveComponent.getAll()` — parts + netports/netflags (`componentType` ∈ part|netport|netflag; ports carry `.net`).
2. Pin tips via `getAllPinsByPrimitiveId` (pins have **no** net field).
3. `sch_PrimitiveWire.getAll()` → `getState_Line()` flat `[x1,y1,…]`.
4. Union-find: coincident coordinates (±1–2 units) + wire polyline vertices; propagate names from netports/netflags.
5. A pin’s net = named group of its tip. Floating = group with no name / only the part pin.

GUI `.tel` / manufacture netlist export is final ground truth when available.

## Bridge notes
- Project open + schematic page active required.
- Extension: **允许外部交互** + show in menu; re-run gateway after bridge restart.
- macOS: bridge may need dual-stack bind (`localhost` → IPv6).
- Prefer API/MCP over computer-use for bulk edits.

## With project quality gate
Still run [立创原理图质量](sand-workflow:skill-1791562670126) (passives pin-tied, Arm stub style, no 乱接线) after verify.
