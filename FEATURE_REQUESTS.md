# Nord Electro 6D Switcher — Feature Requests & Roadmap

## Shipped (v1.0)
- [x] **18-Pad Tactile Patch Grid** (3×6 portrait / 6×3 landscape, zero-scroll stage layout)
- [x] **Nord Electro 6D MIDI Program Change Engine** (`CC#0` Bank Select MSB = `0`, `CC#32` Bank Select LSB = `0–3`, `PC` = `0–127` for OS v2.x, plus optional OS v1.x legacy mode)
- [x] **Native Android USB MIDI (`MidiManager`)** over Pixel USB-C → Nord Electro 6D USB-B with hot-plug auto-connect
- [x] **Undo Button** (instant revert to previous patch, multi-step history stack)
- [x] **In-App Patch Editor & JSON Import/Export** (long-press any pad or toggle `EDIT` to customize labels, bank `A–Z`, page `1–4`, slot `1–4`, and color tag)
- [x] **Stage Quality-of-Life**: Keep screen awake, haptic feedback, dark OLED-inspired UI

---

## Logged Feature Requests (Backlog)

### 1. Optional Per-Patch BPM + Nord Tempo Sync + Flashing Beat Indicator
**Priority:** Next up (v1.1)

**Goal:**
Allow any patch entry to optionally include a song tempo in **BPM** (e.g., `"bpm": 124`). When that patch is selected:
1. **Visual Tempo Cue:** Display a high-contrast flashing beat dot in the header/OLED bar (and/or subtle pulse on the active pad) locked accurately to the patch's BPM so the player has an instant visual count-in on stage.
2. **Nord Tempo Sync over USB MIDI:** Send the patch's tempo to the Nord Electro 6D alongside the Program Change.

**Technical Notes to Verify During Implementation:**
- Verify on the Nord Electro 6D MIDI CC appendix (Manual p. 33) whether Delay Tempo is best driven via:
  - **Delay Tempo MIDI CC** (direct parameter value mapped from BPM/ms after Program Change), and/or
  - **MIDI Realtime Clock (`0xF8` at 24 PPQN)** (note: Nord Stage 3/4 have a Master Clock synced to `0xF8`; verify Electro 6D behavior on hardware for Delay/Effect sync).
- Add an optional `bpm` field (nullable integer, e.g. `40–240`) to `patches.json`, the in-app Pad Editor, and the Web MIDI app.
- Add a tap-to-mute/toggle visual metronome control in the OLED bar if the player wants to pause the flashing dot mid-song.

---

### 2. Long-Press Tile Actions: Edit & Delete (with Dynamic Add/Reorder)
**Priority:** Next up (v1.1)

**Goal:**
Long-pressing any patch tile opens a quick action menu / editor allowing the player to:
- **Edit** the tile: change the label/song name, Nord Electro 6D Program Change target (`Bank : Page · Slot`), Key, optional BPM, and accent color. *(Note: Long-press to edit name, program change, key, and BPM is already wired in v1.0!)*
- **Delete** the tile (with confirmation) — either clearing the slot or removing the tile dynamically from the grid, plus an `+ Add Tile` action in Edit mode so the setlist isn't fixed to 18 slots.

---

### 3. Automatic Setlist / Songbook Parser from `chords.wiki` URL
**Priority:** Secondary / Experimental (v1.2+)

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
