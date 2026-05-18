# TOTEM 38-Key — Colemak DH ZMK Keymap

```
                 ▄▄▄                                     ▄▄▄
 ▄█████▄    ▄███████████▄    ▄███████   ▄███████   ▄███████   ▄█   █▄    ▄█   █▄
███   ███  ███   ███   ███  ███   ███  ███   ███  ███   ███  ███   ███  ███   ███
███   ███  ███   ███   ███  ███   ███  ███   ███  ███   █▀   ███   ███  ███   ███
███   ███  ███   ███   ███ ▄███▄▄▄███ ▄███▄▄▄██▀  ███       ▄███▄▄▄███▄ ███▄▄▄███
███   ███  ███   ███   ███ ▀███▀▀▀███ ▀███▀▀▀▀    ███      ▀▀███▀▀▀███  ▀▀▀▀▀▀███
███   ███  ███   ███   ███  ███   ███ ██████████  ███   █▄   ███   ███  ▄██   ███
███   ███  ███   ███   ███  ███   ███  ███   ███  ███   ███  ███   ███  ███   ███
 ▀█████▀    ▀█   ███   █▀   ███   █▀   ███   ███  ███████▀   ███   █▀    ▀█████▀
                                       ███   █▀

                              ───  TOTEM  ×  OMARCHY  ───
```

A highly optimized 38-key keymap for the [TOTEM keyboard](https://github.com/abadona/totem), built on ZMK firmware with Colemak DH alpha layout, hand-aware hold-taps, combos, and macros. Designed and daily-driven on [Omarchy Linux](https://omarchy.org/).

![Keymap Visualizer](zmktutorial.html) — open `zmktutorial.html` in your browser for an interactive layer viewer.

## Layout Overview

```
┌─────┬─────┬─────┬─────┬─────┐         ┌─────┬─────┬─────┬─────┬─────┐
│  Q  │  W  │  F  │  P  │  B  │         │  J  │  L  │  U  │  Y  │  ;  │
├─────┼─────┼─────┼─────┼─────┤         ├─────┼─────┼─────┼─────┼─────┤
│  A  │  R  │  S  │  T  │  G  │         │  M  │  N  │  E  │  I  │  O  │
├─────┴┬────┴┬────┴┬────┴┬────┤         ├────┬┴────┬┴────┬┴────┬┴────┤
│ LEX1 │  Z  │  X  │  C  │  D  │         │  V  │  K  │  H  │  ,  │  .  │ REX1
├──────┴┬────┴┬────┴─────┴────┬┴─────────┴────┬┴────┬┴────┬┴─────┬┴────┤
│ LLT1  │ LLT2│     BSPACE    │     SPACE     │ L6  │ RRT3│      │
└───────┴─────┴───────────────┴───────────────┴─────┴─────┴──────┴─────┘
```

**38 keys** · Row1: 10 · Row2: 10 · Row3: 12 (LEX1 + 5L + 5R + REX1) · Thumbs: 6

## Layers

| Layer | Name | Activation | Purpose |
|-------|------|------------|---------|
| **BASE** | Colemak DH | Always active | Main typing layer |
| **L1** | Symbols | Hold Mo L1 (left middle thumb) | Symbols, editing shortcuts |
| **L2** | System | Hold Mo L2 (right middle thumb) | System controls, media, tabs |
| **L3** | Numbers | Hold Del/L3 (left outer thumb) | Numpad, navigation, BT switch |
| **L4** | Mods Right | Hold REX1 (right outer key) | Right-hand modifier chords |
| **L5** | Mods Left | Hold LEX1 (left outer key) | Left-hand modifier chords |
| **L6** | Fn / Sym+Nav | Hold Enter (right inner thumb) | F-keys, workspaces, symbols |

## Key Design Decisions

### Hand-Aware Hold-Taps

Two custom hold-tap behaviors (`lt_l` and `lt_r`) prevent same-hand rolls from accidentally triggering layers:

- **`lt_l`** — placed on left-side keys; hold only fires when a **right-hand** key is pressed
- **`lt_r`** — placed on right-side keys; hold only fires when a **left-hand** key is pressed

This means you can roll fingers on the same hand without ever activating a layer. No misfires.

```dts
// lt_l: hold-trigger-key-positions = RIGHT hand only (positions 5-9, 15-19, 26-31, 35-37)
// lt_r: hold-trigger-key-positions = LEFT hand only  (positions 0-4, 10-14, 20-25, 32-34)
```

### Combos (17 total)

Adjacent finger rolls on **L4, L5, L6** produce punctuation without leaving the home row:

| Keys | Output | | Keys | Output |
|------|--------|-|------|--------|
| A + R | `:` | | N + E | `}` |
| R + S | `[` | | I + E | `]` |
| S + T | `{` | | I + N | `>` |
| A + S | `0` | | E + O | `$` |
| R + T | `<` | | I + O | `'` |
| A + T | `(` | | O + N | `)` |
| W + F | `_` | | G + M | `"` |
| F + P | `#` | | L + U | `Q` |
| U + Y | `-` | | | |

30ms timeout — fast and intentional.

### Macros

Pre-built shortcuts for common workflows:

- **GUI combos**: `⌘Space`, `⌘Enter`, `⌘⌥Space`, `⌘⌥Enter`, `⌘Tab`, `⌘Esc`, `⌘PrtSc`
- **Editor shortcuts**: `⌘C`, `⌘V`, `⌘^V`, `⌘^B`, `^P`, `^⇧P`, `^/`
- **Unicode**: `ñ` via `U+00F1` sequence
- **Terminal**: `Ctrl+\ → Ctrl+N` (tmux pane), `Ctrl+Alt+F3`
- **One-shot**: `gui_shift` sticky key for `⌘⇧`

### Thumb Layout

```
[LLT1]  [LLT2]  [  BSPACE  ]    [  SPACE  ]  [L6/Enter]  [RRT3]
 Del/L3   Mo L1                  Space       Enter/L6     Mo L2
  (lt_l)                           (lt_r)
```

- **LLT1** (left outer thumb): Tap = Delete, Hold = L3 Numbers (hand-aware)
- **LLT2** (left middle thumb): Momentary L1 Symbols
- **BSPACE**: Backspace
- **SPACE**: Space
- **L6/Enter** (right inner thumb): Tap = Enter, Hold = L6 Fn (hand-aware)
- **RRT3** (right middle thumb): Momentary L2 System

### Outer Keys (LEX1 / REX1)

- **LEX1** (left outer, pos 20): Tap = Tab, Hold = L5 Mods Left (hand-aware, right-hand key required)
- **REX1** (right outer, pos 31): Tap = Esc, Hold = L4 Mods Right (hand-aware, left-hand key required)
- **Right pinky** (pos 30): Tap = `/`, Hold = Shift (mod-tap)

## Installation

1. Fork or clone this repo into your ZMK config directory
2. Replace `totem.keymap` in your ZMK config with the one from this repo
3. Ensure your `.keymap` file is referenced in your board's `.conf`:
   ```
   CONFIG_ZMK_KEYMAP_FILE="totem.keymap"
   ```
4. Build and flash per [ZMK documentation](https://zmk.dev/docs)

## Interactive Viewer

Open `zmktutorial.html` in any browser to explore all 7 layers visually. Features:

- Click layer buttons to switch views
- Hover any key for detailed tooltip with description
- Combo keys highlighted in yellow on L4/L5/L6
- Macros highlighted in purple
- Color-coded legend at the bottom

## Configuration Tuning

Hold-tap parameters in `totem.keymap`:

| Parameter | Value | Notes |
|-----------|-------|-------|
| `flavor` | `tap-preferred` | Tap is easier than hold |
| `tapping-term-ms` | `200` | Hold threshold |
| `quick-tap-ms` | `150` | Quick double-tap window |
| `require-prior-idle-ms` | `125` | Prevents accidental hold after typing |
| `hold-trigger-on-release` | enabled | Delayed layer activation until release |

Combo timeout: `30ms` — adjust if you find combos too sensitive or too hard to trigger.

## License

MIT — use, modify, and share freely.

## Credits

- [ZMK Firmware](https://zmk.dev) — the firmware powering this keymap
- [TOTEM Keyboard](https://github.com/abadona/totem) — the split ergonomic keyboard
- [Colemak DH](https://colemak.com) — the alpha layout
- [Omarchy Linux](https://omarchy.org/) — the Linux distro this keymap was built and daily-driven on
