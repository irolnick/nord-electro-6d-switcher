# Nord Electro 6D Switcher — Feature Requests & Roadmap

## Shipped (v1.0)
- [x] **18-Pad Tactile Patch Grid** (3×6 portrait / 6×3 landscape, zero-scroll stage layout)
- [x] **Nord Electro 6D MIDI Program Change Engine** (`CC#0` Bank Select MSB = `0`, `CC#32` Bank Select LSB = `0–3`, `PC` = `0–127` for OS v2.x, plus optional OS v1.x legacy mode)
- [x] **Native Android USB MIDI (`MidiManager`)** over Pixel USB-C → Nord Electro 6D USB-B with hot-plug auto-connect
- [x] **Undo Button** (instant revert to previous patch, multi-step history stack)
- [x] **In-App Patch Editor & JSON Import/Export** (long-press any pad or toggle `EDIT` to customize labels, bank `A–Z`, page `1–4`, slot `1–4`, and color tag)
- [x] **Stage Quality-of-Life**: Keep screen awake, haptic feedback, dark OLED-inspired UI

## Shipped (v1.1)
- [x] **Optional Per-Patch BPM + Nord Tempo Sync + Flashing Beat Indicator**
  - High-contrast flashing beat dot pill in the OLED header bar + subtle active-pad LED pulse driven by a drift-free `performance.now()` / `requestAnimationFrame` clock.
  - Tap the BPM pill in the OLED bar to pause/resume the visual beat indicator mid-song (automatically resumes when switching to a new song).
  - Nord Tempo Sync over USB MIDI with configurable mode in `⚙` Settings: **Delay Rate CC#94** (default for Nord Electro 6D, mapped logarithmically across 40–1500 ms and sent after Program Change), **MIDI Realtime Clock (`0xF8` @ 24 PPQN)**, **Both**, or **Off (Visual Only)**.
- [x] **Multi-Setlist Selector & Dynamic Grid Layouts**
  - Top-bar setlist switcher (`Summer of Love`, `Essentials (8)`, `NFS/FFC Dance Main`) that remembers the last used setlist on launch and auto-scales the grid (2×4 for ≤8, 3×4 for ≤12, 3×5 for ≤15, 3×6 for 18).
- [x] **Stage Vertical-Space Optimizations**
  - Optional 4 default starter pads hidden by default (toggleable in `⚙` Settings), single-line OLED bar, and larger song pad typography.

---

## Logged Feature Requests (Backlog)

### 2. Long-Press Tile Actions: Edit & Delete (with Dynamic Add/Reorder)
**Priority:** Next up (v1.2)

**Goal:**
Long-pressing any patch tile opens a quick action menu / editor allowing the player to:
- **Edit** the tile: change the label/song name, Nord Electro 6D Program Change target (`Bank : Page · Slot`), Key, optional BPM, and accent color. *(Note: Long-press to edit name, program change, key, and BPM is already wired in v1.0!)*
- **Delete** the tile (with confirmation) — either clearing the slot or removing the tile dynamically from the grid, plus an `+ Add Tile` action in Edit mode so the setlist isn't fixed to 18 slots.

---

### 3. First-Class Post-Patch MIDI Overrides (`midiAfter`) UI + MIDI Learn + Reusable Macros
**Priority:** Next up (v1.2)

**Goal:**
Promote the existing JSON-only `midiAfter` engine (`cc` and `bankPc` overrides sent 65 ms after Program Change, e.g., `+Vox` via `CC#14 = 25`) to a first-class in-app workflow:
1. **Pad Editor Overrides UI:** Add an `+ Add Override` list inside the long-press Pad Editor supporting:
   - **Named Nord Electro 6D presets** (e.g., *Organ Model: B3 / Vox / Farf / Pipe*, *Rotary Speed: Slow / Fast / Stop*, *Delay On/Off*, *Reverb*, *Drive*) so players don't need to memorize CC numbers.
   - **Raw `CC#` + `Value` + `Badge`** (or `bankPc`) for any custom parameter from the Nord MIDI CC table.
2. **MIDI Learn from Nord Hardware:** Reuse the existing incoming MIDI listener (`handleIncomingMidi`) so tapping **Learn** in the Pad Editor and pressing a button or turning a knob on the Nord Electro 6D automatically captures the exact `CC#` + `value` onto that pad.
3. **Reusable Named Macros:** Save common overrides (e.g., `Vox`, `Fast Rotor`, `Slap Delay`) once in a library and attach them to any song pad across setlists.

---

### 4. Automatic Setlist / Songbook Parser from `chords.wiki` URL
**Priority:** Secondary / Experimental (v1.3+)

**Goal:**
Given a `chords.wiki` book or setlist URL, automatically fetch and parse out the full 18-patch (or N-patch) mapping:
- **Song Name** → Pad label
- **Nord Patch Number** (written in plain text inside the song/setlist notes, e.g. `Z:11`, `Z11`, `P:44`, `P44`) → Program address (`A:11`–`Z:44`)
- **BPM / Tempo** (from song metadata / ChordPro `{tempo: ...}` directive or plain text) → Optional per-patch BPM (feeding Feature #1)

**Technical Notes to Investigate During Implementation:**
- Inspect a sample `chords.wiki` book/setlist URL (and whether it is publicly accessible, requires login/session cookies, or exposes a JSON/ChordPro export).
- Handle regex extraction of Nord Electro 6D patch codes (`\b([A-Za-z]):?([1-4][1-4])\b`) carefully so guitar chord names or lyrics don't false-match (e.g., look for dedicated prefixes/comments or user-configurable pattern).
- Support previewing the parsed mapping in a confirmation list before overwriting the 18 pads (with ability to pick which 18 songs to map if a book contains more than 18 songs).
- Note: On Android, add `android.permission.INTERNET` only when this URL-import feature is enabled (v1.0 requires zero network permissions and runs 100% offline).
