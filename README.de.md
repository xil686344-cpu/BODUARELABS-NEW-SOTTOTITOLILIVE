[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ SottotitoliLive

![SottotitoliLive: Sprich, lies große Zeilen, exportiere](docs/screenshot-sottotitolilive-de.png)

![SottotitoliLive-Demo: starten, live, Stile, speichern — Schritt für Schritt](docs/demo-sottotitolilive-de.gif)

Web-App für **Echtzeit-Untertitel**: sprich und lies große Live-Zeilen, Sitzungen auto-gespeichert, SRT/VTT/TXT-Export. Erkennung nutzt die Browser-Stimme; alles bleibt auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 🎙 Live: große Zeilen in Echtzeit während du sprichst, mehrsprachig
- 💾 Sitzungen auto-gespeichert beim Stopp, mit Volltext
- 📄 Export per Klick: SRT, VTT, TXT
- 🎨 Stile: Textgröße, sichtbare Zeilen
- 🌐 5 UI-Sprachen, null Abhängigkeiten, installierbar, offline-first

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-SottotitoliLive.git
cd BoduareLabs-NEW-SottotitoliLive
```

1. Öffne `index.html` (oder `python3 server.py`), erlaube das Mikro.
2. Live: Sprache wählen, Starten drücken, sprechen.
3. Stopp: Die Sitzung speichert sich selbst; öffne sie unter Sitzungen zum Exportieren.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Die Erkennung nutzt die Browser-Stimme. Interne Docs sind auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
