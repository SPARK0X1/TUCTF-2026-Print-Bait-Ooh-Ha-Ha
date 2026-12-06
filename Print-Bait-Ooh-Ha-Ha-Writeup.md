# TUCTF 2026 — Print Bait Ooh Ha Ha

| Field | Details |
|---|---|
| Event | TUCTF 2026 |
| Category | Misc |
| Challenge | Print Bait Ooh Ha Ha |
| Service | `chal.tuctf.com:30003` |
| Firmware | Marlin 2.1.2 |
| Flag | `TUCTF{r3DW1r3_r360117H_Pr1N7}` |

## 1. Challenge Overview

The challenge exposes a 3D printer over a raw TCP connection. The goal is to investigate the printer, find the files left on its SD card, and recover the message that was printed.

At first glance, the service looks like a simple printer console. The important detail is that it speaks **Marlin**, a firmware commonly used by 3D printers. Its G-code files describe the movements of the printer head, including the paths followed while material is extruded.

The hidden message is not presented as an ordinary text file. It is encoded in the geometry of the printed paths. By identifying the relevant G-code files and reconstructing their extrusion paths, the printed characters can be read and the flag assembled.

## 2. Connecting to the Printer

Connect to the challenge service with Netcat:

```bash
nc chal.tuctf.com 30003
```

The service identifies itself as a **Marlin 2.1.2** printer interface. This is the first useful clue: instead of interacting with a conventional web application or a custom text protocol, we can use Marlin's G-code command interface.

## 3. Enumerating the SD Card

The first task is to inspect the files stored on the printer's SD card. Marlin provides the `M20` command for listing the SD-card directory:

```gcode
M20
```

The listing contains several files. Three G-code files are particularly relevant to the challenge:

```text
HSG_ENCL_v3_FINAL.GCO
PROJ_ELROND_v3.GCO
PROJ_HAILMARY_REV_15c.GCO
```

These filenames are the main leads. Rather than treating them as ordinary documents, we need to examine what the printer is instructed to draw or print.

## 4. Selecting and Running the G-code Files

Marlin provides commands for selecting and starting a file stored on the SD card:

```gcode
M23 filename.GCO
M24
```

- `M23` selects the requested file from the SD card.
- `M24` starts or resumes the selected print job.

The same process is used for each of the three suspicious files. The challenge's printer interface lets us investigate the files through the printer workflow and observe the G-code-driven output.

The important result is that the files contain separate pieces of the hidden message. The text is represented by the paths the printer head follows while extruding material, rather than by a readable flag string in the file's ordinary text.

## 5. Understanding the G-code

A G-code file is a sequence of instructions for controlling the printer. Among the commands commonly found in these files are:

| Instruction / field | Meaning |
|---|---|
| `G0` | Rapid movement, normally without printing material. |
| `G1` | Linear movement; it may also extrude material. |
| `X`, `Y` | Position of the printer head in the horizontal plane. |
| `Z` | Vertical position / layer height. |
| `E` | Extruder position or extrusion amount. |
| `M82` / `M83` | Select absolute or relative extrusion positioning. |
| `G90` / `G91` | Select absolute or relative positioning for movement axes. |

A crucial distinction is the difference between **travel movement** and **extrusion movement**:

- A travel move changes the printer-head position without depositing material.
- An extrusion move changes the position while also advancing the extruder, leaving a physical line behind.

For this challenge, the extrusion paths are the useful data. Plotting every movement indiscriminately can add misleading lines and make the printed characters harder to recognize. The relevant paths are the movements during which material is actually deposited.

## 6. Reconstructing the Printed Text

The G-code can be understood as a sequence of coordinates. To recover the message, the useful information is the printer head's two-dimensional path while extruding.

The reconstruction process is:

1. Read the G-code instructions in order.
2. Track the current `X`, `Y`, and `Z` coordinates.
3. Track the extruder value `E`, taking the file's absolute/relative extrusion mode into account.
4. Distinguish extrusion moves from travel moves.
5. Plot the XY segments where material is deposited.
6. Inspect the resulting strokes as printed characters.
7. Repeat for each suspicious G-code file.

The result is effectively a drawing of the printer's extrusion path. Although the source files are machine instructions, their geometry forms readable text when visualized.

### Why the extrusion mode matters

Some G-code files use absolute extrusion values, while others use relative extrusion values. The mode is selected by `M82` or `M83`. A parser or manual analysis must respect the mode; otherwise, it may incorrectly identify which moves are depositing material.

The same idea applies to coordinate positioning: `G90` and `G91` determine whether movement coordinates are absolute or relative. Correctly tracking the current position is necessary to draw each segment in the right place.

## 7. Results from the Three Files

After reconstructing the extrusion paths, each file reveals one segment of the flag.

### 7.1 `HSG_ENCL_v3_FINAL.GCO`

The first file contains the opening portion:

```text
tuctf{
```

### 7.2 `PROJ_ELROND_v3.GCO`

The second file contains the middle portion:

```text
r3DW1r3_r360117
```

### 7.3 `PROJ_HAILMARY_REV_15c.GCO`

The third file contains the ending portion:

```text
H_Pr1N7}
```

These are separate printed segments, so they must be combined in the order in which the challenge's files reveal the message.

## 8. Reassembling the Flag

Putting the three recovered portions together gives:

```text
TUCTF{r3DW1r3_r360117H_Pr1N7}
```

The first printed segment appears with a lowercase `tuctf` prefix in the reconstructed output. The accepted flag format uses the challenge's uppercase `TUCTF` prefix.

## 9. Final Flag

```text
TUCTF{r3DW1r3_r360117H_Pr1N7}
```

## 10. Key Takeaways

- A raw TCP service may expose a full device command interface rather than a custom application protocol.
- Recognizing Marlin makes its G-code and SD-card commands immediately useful.
- `M20` lists SD-card files, `M23` selects a file, and `M24` starts or resumes the selected print.
- G-code is not merely a list of machine commands; its movement coordinates can encode visual information.
- Travel moves and extrusion moves must be distinguished when reconstructing the printed geometry.
- The flag is split across multiple G-code files and must be assembled in the correct order.

---

**Author:** SPARK  
**Event:** TUCTF 2026  
**Category:** Misc
