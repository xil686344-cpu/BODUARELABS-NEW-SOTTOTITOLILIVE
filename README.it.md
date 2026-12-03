[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ SottotitoliLive

![SottotitoliLive: Parla, leggi grandi righe live, esporta](docs/screenshot-sottotitolilive-it.png)

![Demo SottotitoliLive: avvia, diretta, stili, salvataggio — passo passo](docs/demo-sottotitolilive-it.gif)

Web app per **sottotitoli in tempo reale**: parla e leggi grandi righe live, sessioni salvate in automatico, export SRT/VTT/TXT. Il riconoscimento usa la voce integrata del browser; tutto resta sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 🎙 Live: grandi righe in tempo reale mentre parli, multilingua
- 💾 Sessioni salvate in automatico allo stop, con testo completo
- 📄 Export one-click: SRT, VTT, TXT
- 🎨 Stili: dimensione testo, righe visibili
- 🌐 5 lingue UI, zero dipendenze, installabile, offline-first

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-SottotitoliLive.git
cd BoduareLabs-NEW-SottotitoliLive
```

1. Apri `index.html` (oppure `python3 server.py`), consenti il microfono.
2. Live: scegli la lingua, premi Avvia, parla.
3. Ferma: la sessione si salva da sola; riaprila da Sessioni per esportare.

## Privacy

Tutto resta sul tuo dispositivo (localStorage). Il riconoscimento usa la voce integrata del browser.

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
