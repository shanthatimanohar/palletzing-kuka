# KUKA_KRL_Palletizer

[![KRL](https://img.shields.io/badge/Language-KRL%20(KUKA%20Robot%20Language)-orange)](https://www.kuka.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![KRC](https://img.shields.io/badge/Compatible-KRC2%20%7C%20KRC4-green)]()

KUKA KRL palletizing program (PRO mode) for educational and practical use.  
The project demonstrates a structured palletizing workflow with safety input handling, modular subroutines (pick / check / calculate / place), and grid-based pallet positioning.

## Features

- Modular palletizing structure:
  - `PICK_PART()`
  - `CHECK_PART()`
  - `CALC_PALLET_POS()`
  - `PLACE_PART()`
  - `SAFE_STOP()`
- Grid calculation using `stepX` and `stepY`
- Safety monitoring using interrupt:
  - `$IN[2]` as `SAFETY_OK`
- Ready for PLC integration (inputs/outputs mapped via `SIGNAL`)
- Uses standard KUKA motion:
  - `PTP` (fast positioning)
  - `LIN` (linear moves for approach/pick/place)

## Requirements

- Robot: KUKA (KRC2 / KRC4 compatible)
- Language: KRL (KUKA Robot Language)
- Correct tool/base setup in `.dat`
- Optional: PLC or simulated inputs for `PART_OK` and `SAFETY_OK`

## Project Structure

```
├── Advanced_Palletizing.src   # Main program + subroutines
├── Advanced_Palletizing.dat   # Tool/base + pick/place points + steps
└── README.md                  # This documentation
```

## Quick Start

### 1. Load Files onto Controller

1. Copy `Advanced_Palletizing.src` and `Advanced_Palletizing.dat` to your KUKA controller
2. Navigate to `KRC:\R1\Program\` (or your preferred program directory)
3. The program will appear as `Advanced_Palletizer_PRO_Mode` in the program list

### 2. Configure Tool and Base

On the smartPAD:
1. Navigate to **Start-up → Tool/Base**
2. Set **Tool 1** to your gripper's TCP (Tool Center Point)
3. Set **Base 1** to your pallet reference frame

Default values in [`Advanced_Palletizing.dat`](Advanced_Palletizing.dat):
```krl
TOOL_DATA[1] = {X 0, Y 0, Z 200, A 0, B 0, C 0}  ; Gripper TCP
BASE_DATA[1] = {X 500, Y 0, Z 0, A 0, B 0, C 0}  ; Pallet base
```

### 3. Teach Pick and Place Positions

Modify these E6POS points in the `.dat` file to match your setup:

```krl
P_PICK       = {X 0, Y 0, Z 50, A 0, B 0, C 0}       ; Pick position
P_PLACE_START = {X 300, Y -150, Z 50, A 0, B 0, C 0} ; First place position
```

### 4. Run the Program

1. Select `Advanced_Palletizer_PRO_Mode` in the program navigator
2. Switch to **T1** (manual mode) for initial testing
3. Press and hold the **Start** button
4. Verify motion before switching to **AUT** (automatic mode)

## Configuration

### Pallet Grid Parameters

Edit these values in [`Advanced_Palletizing.src`](Advanced_Palletizing.src:51-52) and [`Advanced_Palletizing.dat`](Advanced_Palletizing.dat:16-17):

| Parameter | Location | Default | Description |
|-----------|----------|---------|-------------|
| `maxRows` | `.src` line 51 | `3` | Number of rows on pallet |
| `maxCols` | `.src` line 52 | `4` | Number of columns on pallet |
| `stepX` | `.dat` line 16 | `80.0` | Distance between columns (mm) |
| `stepY` | `.dat` line 17 | `80.0` | Distance between rows (mm) |

### Pallet Grid Visualization

Default configuration (3 rows × 4 columns):

```
     Col 1    Col 2    Col 3    Col 4
     ┌────────┬────────┬────────┬────────┐
     │  80mm  │  80mm  │  80mm  │
Row 1│   1    │   2    │   3    │   4    │
     ├────────┼────────┼────────┼────────┤
     │        │        │        │        │
Row 2│   5    │   6    │   7    │   8    │  ↑
     ├────────┼────────┼────────┼────────┤  │ 80mm
     │        │        │        │        │  ↓
Row 3│   9    │  10    │  11    │  12    │
     └────────┴────────┴────────┴────────┘
     
     ←────────── P_PLACE_START ──────────→
     
Total pallet size: 240mm × 160mm (with defaults)
```

Placement order: Left-to-right, then top-to-bottom (row-major order)

## I/O Mapping

### Outputs

| Signal | I/O | Description |
|--------|-----|-------------|
| `GRIP_CLOSE` | `$OUT[1]` | Close gripper (activate) |
| `GRIP_OPEN` | `$OUT[2]` | Open gripper (release) |

### Inputs

| Signal | I/O | Description |
|--------|-----|-------------|
| `PART_OK` | `$IN[1]` | Part detected / available |
| `SAFETY_OK` | `$IN[2]` | Safety chain OK / cell safe |

> ⚠️ **Important**: If you do not have a PLC connected, these inputs must be provided by simulation/IO forcing, otherwise the program will wait forever.

## Pallet Grid Logic

The placement position is calculated from a start point (`P_PLACE_START`) and two step values (`stepX`, `stepY`):

- Column increases `X`
- Row increases `Y`

Formula inside [`CALC_PALLET_POS()`](Advanced_Palletizing.src:112-121):

```krl
P_CALC = P_PLACE_START
P_CALC.X = P_PLACE_START.X + (c - 1) * stepX
P_CALC.Y = P_PLACE_START.Y + (r - 1) * stepY
```

## Testing Without PLC (Simulation)

If you test offline and do not have a real PLC:

1. Navigate to **I/O → Digital inputs**
2. Force the following values:
   - `$IN[2]` (SAFETY_OK) = `TRUE`
   - `$IN[1]` (PART_OK) = `TRUE`

> ⚠️ **WARNING**: Do this only in simulation/training. Never bypass safety in real production.

## Troubleshooting

| Problem | Likely Cause | Solution |
|---------|--------------|----------|
| Robot doesn't move | `SAFETY_OK` not TRUE | Force `$IN[2] = TRUE` or check safety circuit |
| Robot stops at `CHECK_PART()` | `PART_OK` not TRUE | Force `$IN[1] = TRUE` or check part sensor |
| Robot moves to wrong position | Tool/Base not configured | Verify `TOOL_DATA[1]` and `BASE_DATA[1]` |
| Collision during approach | Approach height too low | Increase `+150mm` offset in subroutines |
| Program not visible | Files in wrong location | Copy to `KRC:\R1\Program\` directory |

## Safety

This program includes an interrupt declared at line 17:

```krl
GLOBAL INTERRUPT DECL 10 WHEN NOT SAFETY_OK DO SAFE_STOP()
```

If `SAFETY_OK` becomes `FALSE`, the robot executes [`SAFE_STOP()`](Advanced_Palletizing.src:139-143):
1. Opens gripper
2. Brakes immediately
3. Returns to HOME position

### Pre-Operation Checklist

- [ ] Correct safety wiring verified
- [ ] Correct tool/base configured
- [ ] Correct approach heights (`+150mm`) for safe motion
- [ ] Emergency stop tested and functional
- [ ] Speed reduced for first test run (T1 mode)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

Created for educational and practical use in industrial robotics applications.

Contributions, issues, and feature requests are welcome!

## Acknowledgments

- KUKA AG for the KRL programming environment
- Industrial robotics community for best practices and patterns
