# FOC Hardware Project

Altium Designer and KiCad hardware projects for an STM32-based servo/FOC (Field-Oriented Control) drive.

This repository contains the PCB design source files for three board projects. Generated outputs (Altium History/previews/logs/outputs, KiCad local history, backups and fabrication outputs) are intentionally excluded via `.gitignore`.

## Projects

### 1. `PCB_SERVO_PRJ`
Main servo/FOC control board (Altium project).

**Contents:**
- `PCB_SERVO_PRJ.PrjPcb` — Altium project file
- `Sheet1.SchDoc` — schematic
- `PCB1.PcbDoc` — PCB layout
- `PCB_SERVO_PRJ.BomDoc` — bill of materials
- `documentation/` — reference datasheets used for the design:
  - `ina240.pdf` — TI INA240 current-sense amplifier
  - `DS_tsc101.pdf` — ST TSC101 high-side current-sense amplifier
  - `infineon-ipg20n10s4l-35a-datasheet-en.pdf` — Infineon IPG20N10S4L-35A N-MOSFET
  - `lm5166.pdf` — TI LM5166 synchronous buck converter

### 2. `PCB_SERVO_PJR_24V`
24V variant of the servo/FOC board (Altium project).

**Contents:**
- `PCB_SERVO_PJR_24V.PrjPcb` — Altium project file
- `Sheet1.SchDoc` — schematic
- `PCB1.PcbDoc` — PCB layout

> Note: the folder name keeps the original project naming (`PJR_24V`).

### 3. `kicad_servo_stmf1`
KiCad 10.0 servo/FOC board project.

**Contents:**
- `kicad_servo_stmf4.kicad_pro` — KiCad project file
- `kicad_servo_stmf4.kicad_sch` — schematic
- `kicad_servo_stmf4.kicad_pcb` — PCB layout (4-layer)

> Note: the internal project file names keep the original name (`kicad_servo_stmf4`).

## Repository structure

```text
.
├── PCB_SERVO_PRJ/          # Main servo/FOC board (schematic, PCB, BOM, docs)
├── PCB_SERVO_PJR_24V/      # 24V servo/FOC board variant (schematic, PCB)
├── kicad_servo_stmf1/      # KiCad servo/FOC board (project, schematic, PCB)
├── .gitignore
└── README.md
```

## Notes
- Source design files only; generated Altium and KiCad files/folders are not tracked.
- The component library is not included in this repository.
