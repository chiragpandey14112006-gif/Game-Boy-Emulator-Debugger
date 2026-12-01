##Game Boy Emulator Debugger




# emu.html — DMG-01 Game Boy Emulator & Debugger

[![Tech](https://img.shields.io/badge/Stack-Vanilla%20HTML%20%7C%20CSS%20%7C%20JS-f7df1e?style=flat-square&logo=javascript&logoColor=black)](#quick-start)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20(Single%20File)-2ea44f?style=flat-square)](#)
[![Architecture](https://img.shields.io/badge/Target-Sharp%20SM83%20%7C%20DMG--01-0f172a?style=flat-square)](#architecture)

A single-file, zero-dependency Nintendo Game Boy (DMG-01) emulator and real-time hardware debugger running natively in the browser.

`emu.html` packs a cycle-stepped Sharp SM83 CPU, scanline PPU, falling-edge hardware timer, 4-channel Web Audio APU, cartridge MBC mapper, SM83 disassembler, breakpoint debugger, and live VRAM/OAM/hex inspectors into a single standalone HTML file with two hand-assembled built-in SM83 ROMs.

---

## Features

- **Cycle-Stepped Sharp SM83 CPU**: Full standard + `0xCB`-prefixed instruction set with M-cycle-level bus stepping (`4` T-cycles per M-cycle), `DAA`, delayed `EI`, `HALT` / `HALT` bug behaviour, and all 5 hardware interrupt vectors (`0x0040`–`0x0060`).
- **DMG-01 Scanline PPU (160×144 @ 59.73 Hz)**: Renders Background, Window (`WY`/`WX`), and OAM Sprites (up to 10 per scanline, `8×8` & `8×16`, X/Y flip, priority bit, `OBP0`/`OBP1`), OAM DMA (`0xFF46`), Mode `0`–`3` state transitions (`456` dots/line, `154` lines/frame), and `STAT` (`LYC=LY` & mode) interrupts.
- **Falling-Edge Hardware Timer & Serial Link**: 16-bit internal `DIV` counter driving falling-edge `TIMA` increments (`TAC` bit taps `9, 3, 5, 7`) plus an interactive Serial Link console (`SB 0xFF01` / `SC 0xFF02`) compatible with Blargg test ROM serial output.
- **4-Channel Web Audio APU**: Real-time browser audio synthesis for Pulse 1, Pulse 2, 4-bit Wave RAM (`0xFF30`–`0xFF3F`), and 7/15-bit LFSR Noise channels.
- **Cartridge & MBC Support**: Load `.gb` ROMs via drag-and-drop or file picker with support for `ROM-Only`, `MBC1` (ROM/RAM banking & mode switch), and `MBC3`.
- **Built-in Interactive Debugger & Inspectors**:
  - Live **SM83 Disassembler** with `LDH` I/O register decoding and click-to-toggle breakpoints.
  - Granular execution stepping: **Step Op**, **Step Line** (1 scanline), **Step Frame**, **Run/Pause**, and **Reset**.
  - Live **Registers & Flags** (`AF`, `BC`, `DE`, `HL`, `SP`, `PC`, `LCDC`, `STAT`, `DIV`, `TIMA`, `IE`, `IF`, `Z/N/H/C/IME/HALT`, and M-cycle counter).
  - **3-Tab Inspector**: Live Memory Hex + ASCII dump around `PC`, `128×96` VRAM Tile viewer (`0x8000`, 192 tiles), and OAM Sprite attribute table.
- **Two Built-in SM83 Machine-Code ROMs**: Boots immediately into an interactive scrolling checkerboard + D-pad-controlled orb sprite demo (`DMG_BOUNCE`) or a Serial Port sanity check (`CPU_SANITY`).

---

## Architecture

```text
  .gb ROM / Built-in SM83 ROM
               │
               ▼
   Cartridge (ROM-Only / MBC1 / MBC3)
               │
               ▼
    ┌───────── MMU (64 KB Bus: ROM, VRAM, ERAM, WRAM, OAM, I/O, HRAM) ─────────┐
    │                    │                        │                             │
    ▼                    ▼                        ▼                             ▼
Sharp SM83 CPU      Scanline PPU           DIV/TIMA Timer               4-Ch Web Audio APU
(tickM: 4 T-cyc)    (Modes 0-3, DMA)       (Falling-Edge IRQ)           (Pulse/Wave/Noise)
    │                    │                        │                             │
    └────────────────────┴────────────────────────┴─────────────────────────────┘
                                        │
                                        ▼
        Browser UI: 160x144 Canvas LCD | Serial Console | SM83 Disassembler | Inspectors
```

### Memory Map Implemented

| Range | Region | Details |
| :--- | :--- | :--- |
| `0x0000`–`0x7FFF` | Cartridge ROM | Fixed Bank 0 + switchable ROM banks (`MBC1` / `MBC3`) |
| `0x8000`–`0x9FFF` | VRAM (8 KB) | Tile data & BG/Window tilemaps (`0x9800` / `0x9C00`) |
| `0xA000`–`0xBFFF` | External RAM | Switchable cartridge RAM (`ramEnable` gated) |
| `0xC000`–`0xFDFF` | WRAM + Echo | 8 KB Work RAM mirrored across `0xE000`–`0xFDFF` |
| `0xFE00`–`0xFE9F` | OAM (160 B) | 40 sprite attribute entries (populated directly or via DMA `0xFF46`) |
| `0xFF00`–`0xFF7F` | I/O Registers | Joypad, Serial (`SB`/`SC`), Timer, Interrupts (`IF`), APU, PPU |
| `0xFF80`–`0xFFFE` | HRAM (127 B) | High-speed zero-page stack/variables |
| `0xFFFF` | `IE` Register | Interrupt Enable mask |

---

## Quick Start

No build step, bundler, or local server is required.

1. Download or clone the repository:
   ```bash
   git clone [https://github.com/chiragpandey14112006-gif/dmg-emulator.git](https://github.com/chiragpandey14112006-gif/dmg-emulator.git)
   cd dmg-emulator
   ```
2. Open `emu.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
3. Test immediately with the **Built-in Homebrew Demo**, switch to **Built-in CPU Sanity ROM** to verify Serial Link output (`DMG-01 OK`), or drag and drop any `.gb` ROM (including Blargg's `cpu_instrs` test ROMs) onto the dropzone.

### Controls

| Game Boy Button | Keyboard | On-Screen |
| :--- | :--- | :--- |
| **D-Pad** | `Arrow Keys` | Touch / Mouse D-Pad |
| **A** | `Z` | `A` button |
| **B** | `X` | `B` button |
| **Start** | `Enter` | `STA` button |
| **Select** | `Left / Right Shift` | `SEL` button |

---

## Core API (`window.DMG`)

The emulation core (`<script id="gb-core">`) is decoupled from the DOM and exported on `globalThis.DMG`, allowing programmatic or headless Node.js execution for automated ROM testing:

```js
const { GameBoy, makeBuiltinRom, disassembleAt } = globalThis.DMG;

const gb = new GameBoy(makeBuiltinRom('cpu_smoke'), (ch, fullLog) => {
  console.log('Serial:', fullLog);
});

for (let f = 0; f < 5; f++) gb.runFrame();
console.log(disassembleAt(gb, gb.PC));
```

---

## Current Scope & Next Milestones

`emu.html` focuses on clean, readable single-file DMG-01 hardware emulation and live debugging. Current constraints:

- Audio uses Web Audio `ScriptProcessorNode` (legacy API) and simplified channel envelope/sweep logic.
- Cartridge mapper support covers `ROM-Only`, `MBC1`, and `MBC3` (no `MBC2`/`MBC5` or MBC3 RTC clock registers yet).
- Battery-backed save RAM (`ERAM`) is kept in memory for the current session without `localStorage` persistence.

### Next Milestones
- [ ] Migrate APU rendering from `ScriptProcessorNode` to `AudioWorklet` with full length/envelope/sweep frame sequencer
- [ ] Add `MBC5` support and `localStorage` `.sav` battery RAM persistence + Save States (JSON/binary snapshots)
- [ ] Pass full Blargg `cpu_instrs` and `instr_timing` suites via a headless Node.js CI runner loading `#gb-core`
- [ ] Add cycle-accurate PPU pixel FIFO and VRAM tilemap/background scroll overlay viewer

---

## Author

Built by **Saksham Pandey** ([`@chiragpandey14112006-gif`](https://github.com/chiragpandey14112006-gif))
