# Nord Electro 6D — 18-Pad MIDI Program Switcher

A fast, offline-first Web MIDI Progressive Web App (PWA) for switching programs on a **Nord Electro 6D** from a Pixel Android phone over **USB-C → Nord USB-B**.

**Live App (GitHub Pages):** `https://irolnick.github.io/nord-electro-6d-switcher/`

## Features
- **18 zero-scroll tactile pads** (3×6 portrait / 6×3 landscape)
- **Nord Electro 6D Bank Select + Program Change** (`CC#0` MSB = 0, `CC#32` LSB = 0–3, `PC` = 0–127 for OS v2.x, plus optional OS v1.x legacy mode)
- **Undo button** to instantly revert to the previous patch
- **Edit Mode / Long-Press** to customize any label, Bank (`A–Z`), Page (`1–4`), Slot (`1–4`), or color tag directly on your phone (or edit `patches.json`)
- **Per-patch BPM visual beat indicator + Nord Tempo Sync** — high-contrast flashing beat dot in the OLED bar (tap to pause/resume mid-song), subtle active-pad pulse, and USB MIDI tempo sync via **Delay Rate CC#94** and/or **MIDI Clock (`0xF8` @ 24 PPQN)**
- **Offline PWA + Screen Wake Lock** — install via Chrome `⋮ → Add to Home screen / Install app` for full-screen, offline stage use

## Nord Electro 6D Setup
1. Connect Pixel USB-C → USB-C-to-USB-B data cable (or OTG adapter) → Nord Electro 6D rear USB-B port.
2. On the Nord Electro 6D:
   - `System #11 (Channel) → Global`: `1` (or match the channel in `⚙` Settings)
   - `System #12 (Ctrl/PC Mode) → PC`: `Rcv` or `Snd/Rcv` (and `Ctrl` → `Rcv` or `Snd/Rcv` for Delay Rate `CC#94` and `+Vox` overrides)
3. Open the app in Chrome on your Pixel, tap **Connect MIDI** (or any pad), and tap **Allow**.

See [FEATURE_REQUESTS.md](./FEATURE_REQUESTS.md) for the roadmap.
