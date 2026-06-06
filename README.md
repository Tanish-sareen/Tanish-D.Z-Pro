# 🎧 Tanish DJ Pro

A fully browser-based **4-deck DJ application** built with vanilla HTML, CSS, and the Web Audio API. No installs, no dependencies, no backend — just open `index.html` and mix.

**Built by [Tanish Sareen](https://github.com/tanishsareen)**
LIVE AT https://tanish-sareen.github.io/Tanish-D.Z-Pro/
---

## ✨ Features

| Feature | Details |
|---|---|
| **4 Independent Decks** | A, B, C, D — each fully isolated |
| **Real Waveform Display** | Rendered from audio buffer data via Canvas |
| **Volume Control** | Per-deck 0–150% + master volume |
| **Crossfaders** | A↔B and C↔D with snap buttons |
| **3-Band EQ** | Hi / Mid / Lo shelving filters per deck |
| **Pitch / Tempo** | ±8% pitch shift with real playback rate adjustment |
| **BPM Detection** | Auto-estimated on load |
| **BPM Sync** | Per-deck SYNC or SYNC ALL to master BPM |
| **Tap BPM** | Tap to set master BPM manually |
| **Hot Cues** | 8 color-coded cue points per deck (right-click to delete) |
| **Loop Engine** | Manual IN/OUT or auto beat loops (½, 1, 2, 4 bars) |
| **Cue Button** | Set cue point while playing, return to it while stopped |
| **Beat Grid** | 16-step visual beat indicator synced to master BPM |
| **VU Meter** | Live master output level with dB readout |
| **Library** | Drag & drop multiple tracks, search, sort by name or BPM |
| **Mix Recording** | Record master output → auto-downloads as `.webm` |
| **Keyboard Shortcuts** | Full keyboard control (see below) |

---

## 🚀 Quick Start

**Option 1 — Just open it:**
```
Double-click index.html
```
Opens in any modern browser. No server needed.

**Option 2 — Local server (recommended for some browsers):**
```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```
Then go to `http://localhost:8080`

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `A` | Play / Pause Deck A |
| `S` | Play / Pause Deck B |
| `D` | Play / Pause Deck C |
| `F` | Play / Pause Deck D |
| `Q` | Cue Deck A |
| `W` | Cue Deck B |
| `E` | Cue Deck C |
| `R` | Cue Deck D |
| `T` | Tap BPM |
| `←` `→` | Move A↔B Crossfader |
| `1` – `8` | Set / Jump Hot Cue on active deck |

---

## 🎚️ How to Mix

1. **Load tracks** — click any deck's load zone, or drag audio files onto it. Drop multiple files onto the library at the bottom.
2. **Set BPM** — tracks auto-detect BPM. Hit **SYNC** on a deck to match it to the master BPM, or **SYNC ALL** to align everything.
3. **Crossfade** — drag the A↔B or C↔D crossfader. Snap buttons jump to full left, center, or full right instantly.
4. **EQ** — cut the lows on the incoming track, bring them up as the other fades. Standard DJ technique.
5. **Hot Cues** — during playback, press a numbered cue button to mark that moment. Press again to jump back to it instantly. Right-click to delete.
6. **Loops** — hit **IN** at your loop start, **OUT** at the end. Or use the beat buttons (½, 1, 2, 4) for instant auto-loops. Hit **LOOP** to toggle.
7. **Record your mix** — click **⬤ REC** before you start. Hit **⬛ STOP** when done. A `tanish-mix.webm` file downloads automatically.

---

## 🌐 Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "initial release"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/tanish-dj-pro.git
git push -u origin main
```

Then go to your repo → **Settings → Pages → Source: main branch / root** → Save.

Your app will be live at:
```
https://YOUR_USERNAME.github.io/tanish-dj-pro/
```

---

## 🛠️ Tech Stack

- **HTML5** — single file, zero dependencies
- **Web Audio API** — real audio engine with BiquadFilter nodes for EQ, playback rate for pitch
- **Canvas API** — waveform rendering from raw PCM buffer data
- **MediaRecorder API** — mix recording to WebM
- **CSS Custom Properties** — full dark theme with per-deck accent colors

---

## 📁 Project Structure

```
tanish-dj-pro/
├── index.html      # The entire app — HTML + CSS + JS
└── README.md       # This file
```

---

## 🎵 Supported Audio Formats

MP3 · WAV · FLAC · AAC · OGG · and any format your browser's audio decoder supports.

---

## 📝 License

MIT — free to use, modify, and share.

---

*Made by Tanish Sareen*
