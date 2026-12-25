# cnSphinx Long

The long hotend version of [cnSphinx Short](../cnSphinx/README.md). Same CNC plates and same center housings, with new CPAP ducts for long, high-flow hotends.

**Already have a cnSphinx Short?** The plates, center housing and belt clips carry over. Print the duct for your hotend and add a 2510 heatsink fan.

> ⚠️ **Work in progress.** cnSphinx Long is under active development and has not been finalised. Geometry, hardware compatibility and fitment are all subject to change, and the files here may be revised or replaced without notice. Print, cut or machine at your own risk, and check back for updates before committing to a batch.

---

## 📸 CAD

Monolith version shown with Tricorn, Sherpa Mini and Beacon RevH.

| Isometric | Front | Side |
|:-----------:|:----------:|:----------:|
| <img src="Images/cnSphinx_long_cad_iso.png" alt="cnSphinx Long CAD isometric view with Tricorn, Sherpa Mini, SLM center and CPAP duct" width="260"> | <img src="Images/cnSphinx_long_cad_front.png" alt="cnSphinx Long CAD front view" width="260"> | <img src="Images/cnSphinx_long_cad_side.png" alt="cnSphinx Long CAD side view" width="260"> |

☕ Want to help support my prototyping and development work? Tips on [Ko-fi](https://ko-fi.com/rileyrandall) help me keep iterating and adding hardware compatibility. Never expected, always appreciated.

---

## 🧩 Design

cnSphinx Long is built around the same **two CNC cut plates** as cnSphinx Short — a hotend plate and an extruder plate — paired with a **center housing** available in two forms:

- **SLM** — SLM printed out of aluminum
- **FDM** — printed, for anyone without SLM access

What's different is the duct. One CPAP inlet feeds **four outlets around the nozzle**, two in front and two behind, and the duct also carries the probe and the hotend fan.

<img src="Images/cnSphinx_long_ducts.png" alt="The three cnSphinx Long CPAP ducts: RapidoX, Tricorn, and Goliath / CHC XL" width="700">

### Why do the ducts look different?

Sphinx tLW and cnSphinx Short carve their air channels out of a solid body. Long hotends hang more mass below the rail, so on cnSphinx Long every gram in the duct counts toward keeping the center of mass balanced. The extra material was stripped away, leaving only a thin wall around the airflow.

The outside is new, but the inside isn't: **the air channels follow the same design philosophy as the other two versions**, shaped around the airflow first.

---

## ⚖️ Center of Mass

The center of mass sits right on the X rail, centered side to side and top to bottom to within 0.03 mm in CAD. The black and white marker shows its position. CAD mass is **309 g** with Tricorn and Sherpa Mini, not including the rail carriage, probe or wiring.

<img src="Images/cnSphinx_long_com.png" alt="cnSphinx Long mass properties in Onshape, with the center of mass marker on the X rail" width="400">

---

## 💨 Simulated Performance

Tricorn duct, WS9290 blower at full speed:

| | |
|---|---|
| **Airflow** | 507 L/min |
| **Jet speed** | 104 m/s rear, 78 m/s front |
| **Air speed at the print** | 56 m/s average, 1 mm above the print and 3–10 mm from the nozzle |
| **Duct efficiency** | About 87% of the inlet pressure reaches the outlets |

<img src="Images/cnSphinx_long_airflow_cfd.png" alt="CFD air speed through the nozzle area and 1 mm above the print" width="700">

SLM center, Tricorn and Sherpa Mini on an MGN12H Z2 rail:

| | |
|---|---|
| **First toolhead mode** | 331 Hz |
| **Nozzle movement at 50,000 mm/s²** | 7.9 µm in Y, 3.6 µm in X |

*These are CFD and FEA results, not measurements. They were run on the previous revision of the Tricorn duct, without the Tricorn bucket; the outlets are unchanged since then. Airflow is shown at 480 L/min. The vibration numbers use estimated screw joint and rail stiffness, and cover the toolhead and rail block only, not the X beam, belts or frame, so expect lower frequencies from input shaping on a real printer. The duct's hose tube has its own modes near 187 and 204 Hz, with almost no nozzle movement.*

---

## ⚙️ Compatibility

**Hotends** - cooled by a 2510 fan mounted to the duct
- Tricorn (use with the bucket installed)
- Goliath
- CHC XL
- RapidoX
- Rapido 2 UHF

**Extruders**
- Sherpa Mini
- Sherpa Heavy

**Probes**
- Beacon
- Cartographer
- Sharto

Using a Chube Compact or Tricorn Short? See [cnSphinx Short](../cnSphinx/README.md).

---

## 🔩 Hardware

- **2 × M3×30 standoffs (threaded)** — required
- **1 × 2510 fan** — required, hotend cooling
- **4 × M3 heat-set inserts** — 2 for the duct mount, 2 for the probe
- **CPAP hose, 19 mm ID** — the duct inlet is 18 mm OD with a 19 mm lip

---

## 🖨️ Duct Print Settings

- **ABS**, 5 walls, 5 top/bottom layers, 20% infill

---

## 📁 Files

You need both plates and **one** duct from `common/`. After that, pick the folder matching your carriage.

### `common/`

| File | Part |
|---|---|
| `hotend_plate.step` | Hotend plate — CNC cut (same as cnSphinx Short) |
| `extruder_plate.step` | Extruder plate — CNC cut (same as cnSphinx Short) |
| `tricornLongDuct.step` | CPAP duct, Tricorn — FDM printed |
| `goliathChcxlDuct.step` | CPAP duct, Goliath and CHC XL — FDM printed |
| `rapidoXDuct.step` | CPAP duct, RapidoX — FDM printed |

### `monolith/` (Carbonara Friendly)

| File | Part |
|---|---|
| `slm_monolith - left_belt_clip.step` | Left belt clip |
| `slm_monolith - right_belt_clip.step` | Right belt clip |
| `slm_monolith_center.step` | Center housing — SLM |
| `fdm_monolith_center.step` | Center housing — FDM |

### `voron/`

| File | Part |
|---|---|
| `slm_voron - left_clip.step` | Left clip |
| `slm_voron - right_clip.step` | Right clip |
| `slm_voron_center.step` | Center housing — SLM |
| `fdm_voron_center.step` | Center housing — FDM |

All files are STEP, exported from Onshape in millimetre-scale metric units.

---

See the [main README](../README.md) to compare Sphinx versions.
