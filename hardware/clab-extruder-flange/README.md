# CLAB paste extruder: flange mount + auger coupler

**Designed and fabricated by Myles Lack-Zell**, 2026-11-24, **SLS printed at Fab Hub Kendall**, Cambridge, MA. Status: current design, **used for the [first mashed-potato extrusion](../../docs/05-mashed-potato-test.md)** on 2026-11-24.

Two parts that adapt the CLAB modular paste extruder to the reBot B601-RS, so that the arm's own **motor 7** (RobStride RS-00) turns the auger.

| Part | What it is | Size (mm) | Volume |
|---|---|---|---|
| **Main body, modified flange** | The CLAB paste extruder main body with a modified top flange. Keeps the side feed inlet and the nozzle outlet. | 72.9 × 129.0 × 57.0 | 86.2 cm³ |
| **Flange coupler for CLAB auger** | Connects motor 7's output to the auger. Ø35 mm flange with 6 × Ø3 mm holes, Ø20 mm hub, **Ø12 mm bore** for the auger shaft, Ø4 mm cross hole for a pin. | 35.0 × 34.3 × 35.0 | 12.0 cm³ |

<p>
<img src="../../images/clab-extruder-flange/mainbody-preview.png" alt="Modified CLAB main body: Y-shaped body with side inlet, top flange and side mounting tabs">
<img src="../../images/clab-extruder-flange/coupler-preview.png" alt="Flange coupler: 6-hole flange and hub with 12 mm bore and cross-pin hole">
</p>

## Files

| File | Format | Notes |
|---|---|---|
| [`stl/clab-paste-mainbody-modified-flange.stl`](stl/clab-paste-mainbody-modified-flange.stl) | STL, mm | Watertight, 1 body |
| [`stl/flange-coupler-for-clab-auger.stl`](stl/flange-coupler-for-clab-auger.stl) | STL, mm | Watertight, 1 body |
| [`step/clab-paste-mainbody-modified-flange.step.zip`](step/clab-paste-mainbody-modified-flange.step.zip) | STEP AP214, mm, **zipped** | 68 MB unzipped. Converted from a mesh (≈61,000 flat faces), so it opens fine but is hard to edit as a solid. |
| [`step/flange-coupler-for-clab-auger.step`](step/flange-coupler-for-clab-auger.step) | STEP AP214, mm | Clean solid (16 faces), easy to edit |

The STL and STEP of each part were checked against each other: same dimensions and volume.

> **Note on file names:** in Myles's original export the two STL names were swapped (the file called "flange-coupler" was the main body). They are named correctly here.

## Printing and assembly

- For the mashed-potato test, Myles **SLS printed** both parts at Fab Hub Kendall. SLS gives dense, strong parts with no supports, which suits the internal channels of the main body.
- PLA (FDM) prints are fine for checking fit first.
- The 6 holes in the coupler are Ø3.0 mm. Check whether you want them as M3 clearance holes (open up to Ø3.2–3.4 mm) or as holes to tap or self-tap into.
- The 12 mm bore fits a 12 mm auger shaft. Drill the Ø4 mm cross hole through the shaft too and use a pin to carry the torque.
- These parts are not load-rated. Check them for cracks after each run.

## Credit and license

- The main body is a **modified version of the CLAB modular paste extruder main body**. All credit for the original extruder design goes to its authors. Myles modified the flange.
- The flange coupler is Myles's own design.
- Both files are shared here under the repository's hardware license, [CERN-OHL-W-2.0](../../LICENSE-HARDWARE). The original CLAB design remains under its own terms.
