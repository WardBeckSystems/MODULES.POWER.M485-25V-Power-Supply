# M485 25V Power Supply · Power

Ward-Beck Systems M485, 1979|12. Wiki page: [M485 on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/WBSps.ca/Github.WardBeckSystems/MODULES.POWER.M485-25V-Power-Supply/)

| Folder | What is in it | Files |
|---|---|---|
| [SCHEMATICS/](SCHEMATICS/) | electrical drawings: schematics, functional diagrams, component layouts, wiring | 12 |
| [MECHANICAL/](MECHANICAL/) | front panels, cover plates, metalwork, assemblies; the front panel as vectors | 15 |
| [PHOTOS/](PHOTOS/) | photographs of the module | 1 |
| [KICAD/](KICAD/) | KiCad schematics traced from the drawings, the symbol, PCB projects | 4 |
| [OCR/](OCR/) | the note of every file: date, origin, title block, OCR text | 6 |

<!-- module data: tools/module_specs.py, tools/forum_quotes.py -->

**On the WBSps forum (2006|39 - 2014|47):** [1 topic](FORUM.md): what owners and technicians said about it.

**Rumblings from the factory:** [10 answers](RUMBLINGS.md) from the Beck family: how it was made, bought and looked after.

<!-- /module data -->

## Mechanical

_Mechanical drawings: front panels, cover plates, metalwork and hardware (-03- drawings), AutoCAD files, each with its `(EXTRACTED).svg` vectors; `<module> - front panel.svg` is the front panel as vectors._

## 3-D model

[`MECHANICAL/M485.stl`](MECHANICAL/M485.stl) (GitHub turns it in 3-D) · [view, change and generate it on WBSps.ca](https://wardbecksystems.github.io/WBSps.ca/2026/stl.html?m=M485)

- **Size:** 41 × 178 mm panel, 165 mm deep, 3.2 mm plate (assumed: 1.6" x 7" x 6.5", the common module)
- **From the drawing:** 0 holes and cut-outs, 0 knobs (front panel: `MECHANICAL/M485 - front panel.svg`)
- no drawing of the front panel: the panel is blank
- Made by `tools/module_models.py` (→ `MECHANICAL/M485.model.json`) and `tools/stl/make_stl.mjs` in [WBSps.ca](https://github.com/WardBeckSystems/WBSps.ca); the site makes the same STL from the same JSON.

## Schematics

_Electrical drawings: schematics (-02-), functional diagrams (-01-), component layouts (-06-), wiring (-09-), PCB files (.pcb .dsn), and beside each scan its `(EXTRACTED).svg`: the vectors traced from it._

<table>
<tr><td align="center" valign="top" width="33%"><a href="https://drive.google.com/file/d/1atp29wzJG9rA1Drzv9jMneDx_fQxMKwd/view" title="Open on Google Drive"><img src="https://drive.google.com/thumbnail?sz=w480&id=1atp29wzJG9rA1Drzv9jMneDx_fQxMKwd" width="240" alt="19xx - M485 - DOC - 485-02-001 - POWER SUPPLY SCHEMATIC.jpg"></a><br><sub>19xx - M485 - DOC - 485-02-001 - POWER SUPPLY SCHEMATIC · <a href="SCHEMATICS/19xx%20-%20M485%20-%20DOC%20-%20485-02-001%20-%20POWER%20SUPPLY%20SCHEMATIC%20(EXTRACTED).svg">vectors</a></sub></td></tr>
</table>

## KiCad

_KiCad: a schematic (`.kicad_sch`) traced from each electrical drawing, the module symbol (`.kicad_sym`) and its PCB projects. Traced schematics are the line work only: redraw with symbols over them._

- [19xx - 485-02-001 - ±25V POWER SUPPLY SCHEMATIC - DRN P. Mahoney - ISS 1.kicad_sch](KICAD/19xx%20-%20485-02-001%20-%20%C2%B125V%20POWER%20SUPPLY%20SCHEMATIC%20-%20DRN%20P.%20Mahoney%20-%20ISS%201.kicad_sch)
- [19xx - 485-02-002 - M485A ±25V POWER SUPPLY SCHEMATIC - DRN P. Mahoney - ISS 1.kicad_sch](KICAD/19xx%20-%20485-02-002%20-%20M485A%20%C2%B125V%20POWER%20SUPPLY%20SCHEMATIC%20-%20DRN%20P.%20Mahoney%20-%20ISS%201.kicad_sch)
- [19xx - M485 - DOC - 485-02-001 - POWER SUPPLY SCHEMATIC.kicad_sch](KICAD/19xx%20-%20M485%20-%20DOC%20-%20485-02-001%20-%20POWER%20SUPPLY%20SCHEMATIC.kicad_sch)
- [M485.kicad_sym](KICAD/M485.kicad_sym)

---
Archive: Anthony Peter Kuzub · [WBSps.ca](https://WBSps.ca) · [WBSps.Kuzub.com](https://WBSps.Kuzub.com)
