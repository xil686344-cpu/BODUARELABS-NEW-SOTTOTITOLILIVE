**🇬🇧 English** | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ SottotitoliLive

![SottotitoliLive: Speak, read big live lines, export](docs/screenshot-sottotitolilive-en.png)

![SottotitoliLive demo: go live, real-time, styles, auto-save — step by step](docs/demo-sottotitolilive-en.gif)

Web app for **real-time subtitles**: speak and read big live lines, auto-saved sessions, SRT/VTT/TXT export. Recognition uses your browser built-in voice; everything stays on your device. Runs on **Mac, PC, iOS and Android**. ★ BoduareLabs ©.

## Features

- 🎙 Live: big real-time lines while you speak, multi-language
- 💾 Sessions auto-saved on stop, with full text
- 📄 One-click export: SRT, VTT, TXT
- 🎨 Styles: text size, visible lines
- 🌐 5 UI languages, zero dependencies, installable, offline-first

## Quick start

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-SottotitoliLive.git
cd BoduareLabs-NEW-SottotitoliLive
```

1. Open `index.html` (or `python3 server.py`), allow the microphone.
2. Live: pick the language, press Start, speak.
3. Stop: the session saves itself; reopen it from Sessions to export.

## Privacy

Everything stays on your device (localStorage). Recognition uses the browser built-in voice. Internal docs are in Italian.

## Monterey on Mac Pro 2013 (Trashcan): TIPS and WORKAROUNDS

Written for this Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-core Xeon, 64 GB RAM, dual AMD FirePro D500 — running macOS Monterey (12.x)**, the last official macOS for this machine. Catalina is still supported: below are extra notes for Monterey.

- **Browser**: on Monterey use up-to-date Chrome or Firefox (Safari 16 is fine for basics; mic and dictation work best on Chrome). Everything runs locally: open `index.html` or run `python3 server.py 808X`, then http://localhost:808X.
- **Microphone**: grant it to the browser in System Settings → Privacy & Security; dictation uses the browser's built-in voice.
- **Installable and offline**: on iPhone/Android Share → Add to Home; on Mac/PC it works as an offline page. No account, no cloud.
- **WORKAROUND ports**: if the port is busy change it (`python3 server.py 8085`) or quit the other app — the Trashcan Pack uses 8081–8098.

## License

**MIT © 2026 BoduareLabs** — full text in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>

## Linea base di pensiero — metodo "Ruoli, non contenitori" (2026-12-26)
Vedi `METODO-LINEA-BASE.md` nella root di questa repo (testo completo, 8 fasi).
Attivala con: "applica la linea base" / "brainstorming vero" / "non e' il massimo".
Regola: classifica prima i vincoli (H hard / E engineering / C convenzionale / I ignoto), separa i ruoli dai contenitori, prototipo minimo con soglia scritta prima. Ogni "impossibile" va datato: "impossibile con [strumenti] al [data]".
