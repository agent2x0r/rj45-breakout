# RJ45 Breakout

A compact 4-layer breakout PCB that breaks out an 8P8C shielded RJ45 Ethernet jack (`J1`) straight through (pins 1–8, 1-to-1) to a standard 1×8 2.54 mm vertical pin header (`J2`), with four plated M2 corner mounting holes.

## Design & Panelization

- **Designed in KiCad 10** (with Arbol Form) and passes ERC and DRC with zero errors or warnings.
- **Signal integrity:** The four standard Ethernet pairs (`1–2`, `3–6`, `4–5`, `7–8`) are routed as 100 Ω differential pairs with intra-pair length matching over two unbroken inner ground planes. Because pair `3–6` straddles pair `4–5` on a 1-to-1 pinout, pair `4–5` runs on the bottom layer while the other three run on top—giving zero signal vias across all four pairs.
- **Mechanical & grounding:** The 36 × 35 mm board has four plated M2 mounting holes (`H1`–`H4`, 2.2 mm drill) and six stitching vias tying both inner ground planes and the RJ45 metal shield together.
- **Panelized with KiKit:** The single board is arrayed into a 4 × 4 panel (16 boards, 164 × 160 mm) with 5 mm frame rails on all four sides, 128 mouse-bite breakaway tabs kept clear of the RJ45 overhang, four 2 mm NPTH tooling holes, and six fiducials (top and bottom).

## How to Order

You can order either bare boards (and solder the two through-hole connectors yourself) or assembled boards.

### Option A: Single board
1. Upload `fab/board/rj45-breakout-gerbers.zip` to your PCB fab (JLCPCB, PCBWay, OSH Park, etc.).
2. Select these board settings:
   - **Layers:** 4
   - **Dimensions:** 36 × 35 mm (auto-detected from Gerbers)
   - **Thickness:** 1.6 mm FR-4
   - **Copper weight:** 1 oz outer / 0.5 oz inner
   - **Surface finish:** Lead-free HASL or ENIG (either works well for through-hole)
   - **Impedance control:** Optional (traces are sized for 100 Ω differential on a standard 4-layer 1.6 mm stackup)
3. If ordering assembly (PCBA), upload `fab/board/rj45-breakout-bom.csv` and `fab/board/rj45-breakout-cpl.csv` (top side only). Note that both parts are through-hole, so bare boards + hand soldering is usually cheaper for small quantities.

### Option B: 4 × 4 panel (16 boards per panel)
1. Upload `fab/panel/rj45-breakout-panel-gerbers.zip`.
2. Use the same 4-layer, 1.6 mm, 1 oz / 0.5 oz settings above, plus:
   - **Delivery format:** Panel by customer (1 design, 164 × 160 mm)
   - **Order remark:** *"Panel by customer: rails, fiducials, tooling holes (4 × 2 mm NPTH), and mouse bites are already in the Gerbers—do not add."*
3. If ordering assembly (PCBA), upload `fab/panel/rj45-breakout-panel-bom.csv` and `fab/panel/rj45-breakout-panel-cpl.csv` (top side only; designators are numbered `J1_1`–`J1_16` and `J2_1`–`J2_16`).

## Parts (per board)

| Ref | Qty | Manufacturer | MPN | Description |
| --- | --- | --- | --- | --- |
| `J1` | 1 | Amphenol ICC | `RJHSE5380` | Shielded right-angle 8P8C RJ45 through-hole jack (no LEDs) |
| `J2` | 1 | Wurth Elektronik | `61300811121` | 1×8 2.54 mm vertical through-hole male pin header (any standard 1×8 2.54 mm header fits) |

## Repository Layout

- `rj45-breakout.kicad_pro`, `.kicad_sch`, `.kicad_pcb` — Single-board KiCad 10 project
- `panel/` — KiKit 4 × 4 panelized KiCad project and KiKit config (`.kikit.json`)
- `fab/board/` — Ready-to-order single-board Gerbers (`.zip`), BOM, and CPL
- `fab/panel/` — Ready-to-order 4 × 4 panel Gerbers (`.zip`), BOM, and CPL

## Author & License

Designed by **Nate Brown** ([@ntbrown01](https://x.com/ntbrown01) on X · [agent2x0r](https://github.com/agent2x0r) on GitHub).

Released under the [MIT License](LICENSE).
