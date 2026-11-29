# Bill of materials (BOM)

What we bought (or used from the lab) to turn the reBot B601-RS into a paste/clay printer. Snapshot from **2026-11-27**, compiled by Kim Ducharme, cleaned up 2026-11-28.

Download: [BOM-ReBot-Prints-Clay.xlsx](BOM-ReBot-Prints-Clay.xlsx) · [BOM.csv](BOM.csv)

> The robot arm itself (reBot Arm B601-RS, reBot Arm 102 leader arm, 48 V supply, USB-CAN adapter) is **not** in this list. See Seeed's [reBot-DevArm BOM](https://github.com/Seeed-Projects/reBot-DevArm).

## Totals

| | USD |
|---|---|
| Total of all listed prices | **$416.61** |
| of which: not used (old stepper plan) | $56.54 |
| of which: extra / duplicate tubing | $27.00 |
| of which: not ordered yet | $38.23 |
| **Kit cost for the current design** (without old plan and extras) | **$333.07** |

- Prices are what we paid for the **whole pack**, some including tax or shipping. They are not unit price × quantity.
- **Qty** = pieces used per kit. `—` = unknown, to be confirmed.
- Items with no price (compressor, NEMA 17, G1/4 fittings, PLA) aren't in the totals.

## Status key

| Status | Meaning |
|---|---|
| Bought | Bought and in hand |
| On order | Ordered, not arrived yet |
| Not ordered yet | Planned |
| To confirm | Unclear if ordered; not counted in totals |
| Fab Hub Kendall stock | Taken from the lab, no cost |
| In-house | Printed by us |
| Extra (duplicate) | Bought, but a kit only needs one of these |
| Not used (old stepper plan) | From the earlier plan to drive the auger with a NEMA 17 stepper. The auger is now driven by the arm's **motor 7**, so these aren't needed. |
| Not bought | Considered, chose something else |

## Thread types (important)

The air and paste fittings mix three thread standards that look alike but don't seal together:

- **NPT** (US, tapered, 60°), **BSPT** (British, tapered, 55°), **BSPP / G** (British, straight, 55°).
- 1/8" NPT has 27 TPI, 1/8" BSP has 28 TPI. They will start to thread and then leak.
- Check every port (compressor, cartridge cap, printed extruder inlet) before ordering.

## Parts

### Air circuit

| Component | Supplier | Qty | Price paid | Status | Notes |
|---|---|---|---|---|---|
| [Air compressor, oil-free (Bostitch CAP1512)](https://www.amazon.com/dp/B004285RLS) | Amazon US | 1 | — | Fab Hub Kendall stock | Used the Fab Hub Kendall compressor, so no cost. |
| [1/8" BSP (G1/8) female x 6 mm push-to-connect, pack of 10 (Beduan)](https://www.amazon.com/dp/B07MKJVGGZ) | Amazon US | 1 | $13.99 | Bought | The threaded fitting on the compressor side. Do NOT use 1/8" NPT: 28 vs 27 TPI, it will leak. |
| [6 mm push-to-connect ball valve (manual air on/off)](https://www.amazon.com/dp/B0D28GG76S) | Amazon US | 1 | $13.00 | Bought | Quantity per kit to confirm. |
| [1/4" BSP (G1/4) female x 6 mm push-to-connect, pack of 10 (Beduan)](https://www.amazon.com/dp/B07MNRW14Q) | Amazon US | — | — | Bought | Price and quantity per kit to confirm. |
| [PU tube 6 mm OD / 4 mm ID, 10 m](https://www.amazon.com/dp/B0FK24QPM9) | Amazon US | 1 | $12.00 | Bought | One 10 m roll is enough for a kit. |
| [Pneumatic tubing (TAILONZ)](https://www.amazon.com/dp/B08GCFBN9S) | Amazon US | — | $15.00 | Extra (duplicate) | Extra tubing, also bought. Not needed if you have the 6/4 mm roll above. |
| [PU tube 6 mm x 4 mm, clear, 10 m (Quickun)](https://www.amazon.com/dp/B07WHJ93M6) | Amazon US | — | $12.00 | Extra (duplicate) | Extra tubing, also bought. Same size as the roll above. |
| [6 mm push-to-connect straight union, pack of 20](https://www.amazon.com/dp/B0G3F9S4S1) | Amazon US | 1 | $7.49 | Bought |  |
| [1/4" NPT male x 6 mm push-to-connect (PC6-02), pack of 6](https://www.amazon.com/dp/B0G1CCXKL3) | Amazon US | 1 | $3.99 | Bought | CHECK the cartridge cap first: this assumes a FEMALE 1/4" NPT port. If the cap is male, use a 1/4" NPT female x 6 mm push fitting instead (CEKER B0BBV2JSQP, $9.99). |

### Paste circuit

| Component | Supplier | Qty | Price paid | Status | Notes |
|---|---|---|---|---|---|
| [300 cc syringe barrel with 1/4" NPT outlet (AD300XL class)](https://a.co/d/0a08jC3d) | Amazon US | 2 | $41.00 | Bought | A pressure-tight outlet is the point: air cap rated 100 psi. Luer barrels leak under pressure. |
| [3/8" BSPT male x 1/4" NPT female brass reducer, pack of 2 (uxcell)](https://www.amazon.com/dp/B08XXS81H9) | Amazon US | 2 | $9.55 | Bought | Price includes 6.25% sales tax. BSPT is tapered, not BSPP/G (straight). We think the printed threads it goes into are tapered, but this isn't confirmed. |
| [Female Luer lock connector with 5/32" hose barb, pack of 10](https://www.amazon.com/dp/B08GQF5KRZ) | Amazon US | 10 | $8.60 | On order | Price includes sales tax. Connects the syringe's Luer lock to the 6/4 mm tubing via the barb. Not yet known if the barb holds pressure (no push-to-connect to Luer adapter found). Arriving about Dec 3. |
| [3/8" BSPP (G) male to 1/4" NPT female thread adapter, carbon steel](https://www.threadtoolsupply.com/38-BSPP-to-14-NPT-steel-thread-adapter.html) | ThreadToolSupply | 9 | $56.84 | Bought | $40.50 + $16.34 shipping (USPS Priority, cheapest rate). |
| [Dispensing adapter, 300 cc wide port, 3-piece kit](https://www.amazon.com/dp/B0HS3K1XF5) | Amazon US | 1 | $38.23 | Not ordered yet | Can arrive by Dec 21. |
| [300 cc pneumatic dispenser syringe barrel set with quick fitting](https://www.aliexpress.us/item/3256808933054541.html) | AliExpress | 1 | — | To confirm | $42.99. May replace the current dispenser later; order status to confirm, so not counted in the totals. |

### Auger

| Component | Supplier | Qty | Price paid | Status | Notes |
|---|---|---|---|---|---|
| [Auger screw, stainless steel](https://www.aliexpress.us/item/2251832781660025.html) | AliExpress | 1 | $14.23 | On order | Arriving the first week of December. |
| [Auger screw, 17-4PH stainless steel, binder jetting](https://jlc3dp.com/) | JLC3DP, or a ready-made feed screw from dosieren.de | 1 | — | Not bought | We printed the auger in SLS instead. Ready-made option: https://dosieren.de/en/products/consumables/disposable-feed-screw/ |

### Printed parts

| Component | Supplier | Qty | Price paid | Status | Notes |
|---|---|---|---|---|---|
| Extruder parts, printed in-house (SLS for the first test, PLA for fit tests) | In-house | 1 | $0.00 | In-house | Main body + flange coupler: SLS printed by Myles at Fab Hub Kendall for the first extrusion test. See [hardware/clab-extruder-flange](../clab-extruder-flange/). |
| PLA filament | In-house | — | — | In-house |  |

### Hardware

| Component | Supplier | Qty | Price paid | Status | Notes |
|---|---|---|---|---|---|
| [M3 brass heat-set inserts](https://www.amazon.com/dp/B0CS6VZYL8) | Amazon US | 6 | $8.99 | Bought | Pack size to confirm on the listing. |
| [M3 x 30 mm socket head cap screw, 304 SS, pack of 50](https://www.amazon.com/dp/B0GCSTMJ74) | Amazon US | 2 | $7.99 | Bought |  |
| [M3 x 20 mm socket head cap screw, 304 SS, pack of 50](https://www.amazon.com/dp/B0GCSPZW9J) | Amazon US | 8 | $6.99 | Bought |  |
| [M3 x 8 mm socket head cap screw, 304 SS, pack of 50](https://www.amazon.com/dp/B0GCSKJWNF) | Amazon US | 8 | $6.69 | Bought |  |

### Consumable

| Component | Supplier | Qty | Price paid | Status | Notes |
|---|---|---|---|---|---|
| [Gorilla 2-part epoxy, 0.85 oz syringes, pack of 2](https://www.amazon.com/dp/B001Z3C3AG) | Amazon US | 1 | $8.99 | Bought |  |
| Sio-2 Toffee Caramel stoneware clay, 0.2 mm grog, 27.6 lb | Blick | 1 | $49.61 | Bought | $35.44 + $11.95 shipping + $2.22 tax. |
| [Natural clay, terra cotta, 10 lb (Craft Smart)](https://www.michaels.com/product/10lb-natural-clay-by-craft-smart-10408982) | Michaels | 1 | $12.26 | Bought | Price includes sales tax. |
| [DAS modeling clay, terra cotta, 2.2 lb](https://www.michaels.com/product/das-modeling-clay-10130210) | Michaels | 1 | $12.63 | Bought | Price includes sales tax. |

### Old stepper plan

| Component | Supplier | Qty | Price paid | Status | Notes |
|---|---|---|---|---|---|
| [NEMA 17 + 5:1 planetary gearbox, 17HS19-1684S-PG5](https://www.omc-stepperonline.com/nema-17-stepper-motor-bipolar-l-48mm-w-gear-ratio-5-1-planetary-gearbox-17hs19-1684s-pg5) | StepperOnline (US warehouse) | 1 | — | Not used (old stepper plan) | From Fab Hub Kendall stock. The auger is now driven by the arm's motor 7. |
| [Flexible shaft coupling 8 mm to 12 mm, pack of 2](https://www.amazon.com/dp/B08XV4YGCN) | Amazon US | 1 | $12.99 | Not used (old stepper plan) | Stepper shaft to auger. |
| [Flexible coupling 8 mm to 12 mm, aluminium, pack of 2 (MECCANIXITY)](https://www.amazon.com/dp/B0GFC9TGWL) | Amazon US | 1 | $15.45 | Not used (old stepper plan) | Second coupling option, also bought. |
| [JST-XH 2.54 mm extension leads, 2-5 pin, 200 mm, 20 pcs](https://www.amazon.com/dp/B0D6KSMK1Q) | Amazon US | 1 | $9.97 | Not used (old stepper plan) | Stepper / harness extender. |
| [JST-XH 2-pin female connector with wires (Pololu #1164)](https://www.amazon.com/dp/B0D3LXP611) | Amazon US | 1 | $1.15 | Not used (old stepper plan) |  |
| [JST-XH female connector extender](https://www.amazon.com/dp/B0D1XHJ2C8) | Amazon US | 1 | $9.99 | Not used (old stepper plan) |  |
| [10 MOhm 1/2 W resistors, 1%, pack of 100](https://www.amazon.com/dp/B0BDKVNS9Z) | Amazon US | 1 | $6.99 | Not used (old stepper plan) | Fake temperature input for the stepper controller board. |
