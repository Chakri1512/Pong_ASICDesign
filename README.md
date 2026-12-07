# RTL-to-GDSII ASIC Design of Pong with VGA Controller

A hardware implementation of the classic **Pong** game, designed in Verilog and taken through a complete VLSI flow — from RTL design and verification all the way to a fabrication-ready **GDSII** layout. The game renders to a display over the **VGA protocol** (640×480 @ 60 Hz) and was targeted for a TSMC 180 nm process on a 2×2 mm die.

*Academic / VLSI design course project — University of Utah, ECE (Dec 2024).*

## Engineering results at a glance

| Deliverable | Reported specification |
|---|---|
| Graphics output | VGA, 640 × 480 at 60 Hz |
| RTL | Modular Verilog design and simulation testbenches |
| Target process | TSMC 180 nm |
| Layout footprint | 2 × 2 mm |
| Physical verification | DRC/LVS clean, as reported by the project team |
| Final design artifact | [GDSII layout](final_chip_design.gds) |

This is a four-person academic team project. Results describe the shared design; individual module ownership is not established by this README. The repository documents a layout prepared for foundry submission, not confirmed fabrication, foundry acceptance or measured silicon performance.

[Verification waveforms and block diagram](Verification_Waveforms.pdf) · [System block diagram](block_diagram.png)

## Objective

Implement the classic Pong game using Verilog and a full EDA toolchain for logic synthesis and physical design, using the VGA protocol for video output — demonstrating an end-to-end **RTL-to-tapeout** ASIC design flow.

## Overview

Pong is realized entirely in digital hardware, progressing from **RTL → synthesis → physical design → physical verification → tapeout**. The design is split into modular components for VGA rendering, collision detection, input processing, scoring, and game-state control, then integrated under a top-level module and pushed through synthesis and back-end physical design.

## RTL Modules

| Module | Function |
|--------|----------|
| **VGA Controller** | Sync and timing for a 640×480 @ 60 Hz display; pixel/line counters, sync-pulse generation, and pixel coordinates (`x_pos`, `y_pos`) for rendering |
| **Timer** | 7-bit timer synchronized to the clock; manages delayed and timed game events |
| **Score Logic** | Tracks and updates player scores (`score_left`, `score_right`) and asserts `game_over` when a player wins |
| **Pong Graphics** | Gameplay and rendering — position updates, collision detection, hit/miss signals, and RGB color assignment for paddles, ball, and background |
| **Font** | Generates pixel data for 5×7 character patterns rendered on the VGA display |
| **Top** | Instantiates and controls all modules as the master of the design |

## Design Flow & Tools

| Stage | Tool |
|-------|------|
| RTL design & verification | **QuestaSim** |
| Logic synthesis (netlist + SDC) | **Cadence Genus** |
| Physical design — floorplan, place, route, CTS | **Cadence Innovus** |
| Layout & GDSII | **Cadence Virtuoso** |

The tapeout flow covered: synthesis to a gate-level netlist with timing/area constraints for a 2×2 mm die, post-synthesis simulation, floorplanning, pin assignment, placement & routing, Static Timing Analysis (STA), Clock Tree Synthesis with clock gating for power, polyfill/metalfill for density balancing, a TSMC 180 nm sealring, and final **DRC** and **LVS** checks — producing a **GDSII** file ready for foundry submission.

## Repository Contents

- `*.v` — RTL modules (VGA controller, timer, score logic, pong graphics, font, top) and their testbenches (`*_tb.v`)
- `Verification_Waveforms.pdf` — verification waveforms and system block diagram
- `Waveform_SS/` — per-module simulation waveform and transcript screenshots
- `block_diagram.png` — system block diagram
- `final_chip_design.gds` — final GDSII chip layout (with metalfill and polyfill)

## Reproduction and scope

The repository preserves RTL, testbenches, waveform evidence and the final layout. Reproducing synthesis and physical implementation requires licensed Cadence tools and the appropriate authorized technology libraries and constraints. The final layout is a course deliverable rather than evidence of a manufactured device. No independently measured silicon timing or power is claimed.

## Highlights

- End-to-end VLSI design from RTL to physical layout (tapeout-ready GDSII)
- Real-time VGA graphics rendering at 640×480 @ 60 Hz
- Timing and power optimization via Clock Tree Synthesis (CTS)
- Full physical verification: DRC and LVS clean on TSMC 180 nm

## Team & Credits

This was a **4-person team project** for a VLSI/ASIC design course:

- Ajayvarman Mallapillai
- Philip Johnson ([Phiriel / BeeseChurger](https://github.com/Phiriel))
- Siddharth Kaushal Manga
- Chakradhar Sai Ananthagiri ([Chakri1512](https://github.com/Chakri1512))

Original repository: https://github.com/Phiriel/Pong_ASICDesign

## License

No license was specified in the original project. Please contact the team before reusing this work.
