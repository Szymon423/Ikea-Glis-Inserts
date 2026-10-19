<div align="center">

# IKEA GLIS Inserts

**3D-printable organizer inserts for the small IKEA GLIS box.**
Split the box into 8 compartments for screws, SMD parts, beads or anything else small – with or without lids.

<img src="docs/images/render-03.webp" alt="IKEA GLIS Inserts – v2 with lids, render" width="60%">

![Status](https://img.shields.io/badge/status-printed%20%26%20used-brightgreen)
![Version](https://img.shields.io/badge/version-v2-blue)
![Blender](https://img.shields.io/badge/Blender-model-E87D0D?logo=blender&logoColor=white)
![Material](https://img.shields.io/badge/material-PETG-555)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)](LICENSE)

</div>

---

## Features

- **Made to fit.** Sized for the inside of the IKEA GLIS box.
- **8 compartments.** Two rows of four, footprint ≈ 154 × 89 mm.
- **Two versions.**
  - **v1** – open compartments (height ≈ 59 mm).
  - **v2** – compartments (height ≈ 64 mm) with individual **lids**, so each compartment can be closed separately.
- **Print-ready.** STL files plus ready PrusaSlicer projects (`.3mf`).
- **Editable.** Full Blender scenes are included, so you can change the layout, height or number of compartments.

## Gallery

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/render-01.webp" alt="v1 – insert inside the GLIS box"><br><sub>v1 – inside the GLIS box</sub></td>
    <td align="center" width="50%"><img src="docs/images/render-02.webp" alt="v1 – insert alone"><br><sub>v1 – insert</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/images/render-03.webp" alt="v2 – insert with lids inside the GLIS box"><br><sub>v2 – with lids, inside the GLIS box</sub></td>
    <td align="center"><img src="docs/images/render-04.webp" alt="v2 – insert with lids alone"><br><sub>v2 – insert with lids</sub></td>
  </tr>
</table>

## Printing

| File | What it is |
|---|---|
| [`v1/cups-v1.stl`](01_Hardware/01_3D_Model/3D-Printing/v1/cups-v1.stl) | v1 insert, open compartments |
| [`v1/cups-v1.3mf`](01_Hardware/01_3D_Model/3D-Printing/v1/cups-v1.3mf) | PrusaSlicer project for v1 |
| [`v2/cups-v2.stl`](01_Hardware/01_3D_Model/3D-Printing/v2/cups-v2.stl) | v2 insert |
| [`v2/lids-v2.stl`](01_Hardware/01_3D_Model/3D-Printing/v2/lids-v2.stl) | Set of lids for v2 |
| [`v2/lid-v2-single-mid.stl`](01_Hardware/01_3D_Model/3D-Printing/v2/lid-v2-single-mid.stl) | Single middle lid – quick fit test or spare |
| [`v2/cups-lids-v2.3mf`](01_Hardware/01_3D_Model/3D-Printing/v2/cups-lids-v2.3mf) | PrusaSlicer project: 2× insert + 2× lid set |

Settings used for the prints: **PETG**, 0.4 mm nozzle, 0.2 mm layer height (Original Prusa XL).

> [!NOTE]
> Most STL files are exported from Blender **in metres**. When the slicer asks whether to convert the units (e.g. *"the object appears to be too small"*), choose **yes**.

> [!TIP]
> Print the single lid first to check the fit before printing the whole set.

## Repository structure

```
.
├── 01_Hardware/
│   └── 01_3D_Model/
│       ├── 3D-Printing/
│       │   ├── v1/            # Open insert: STL + print project (3MF)
│       │   └── v2/            # Insert with lids: STLs + print project (3MF)
│       ├── Assets/            # Reference model of the GLIS box (for fitting only)
│       └── model-*.blend      # Blender scenes (v1, v2, v2-wide)
└── docs/                      # Images for this README
```

## License

This project is licensed under [**CC BY 4.0**](LICENSE) (Creative Commons Attribution 4.0 International).

You are free to **use, print, modify, remix and share** these files – also commercially – as long as you **give credit**:
mention the author and link back to this repository, and say if you made changes.

Example credit:

```
Based on "IKEA GLIS Inserts" by Szymon Wąchała – https://github.com/Szymon423/Ikea-Glis-Inserts (CC BY 4.0)
```

> [!IMPORTANT]
> The reference box model in `01_Hardware/01_3D_Model/Assets/GLIS.stl` is included only for fitting and is **not** part of the licensed design.
> This project is not affiliated with or endorsed by IKEA. *IKEA* and *GLIS* are trademarks of Inter IKEA Systems B.V.

---

<div align="center">
<sub>Designed by <b>Szymon Wąchała</b> · 2025–2026</sub>
</div>
