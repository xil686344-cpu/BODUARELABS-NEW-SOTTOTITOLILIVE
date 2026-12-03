[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | **🇪🇸 Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ SottotitoliLive

![SottotitoliLive: Habla, lee grandes líneas, exporta](docs/screenshot-sottotitolilive-es.png)

![Demo SottotitoliLive: inicia, directo, estilos, guardado — paso a paso](docs/demo-sottotitolilive-es.gif)

Web app para **subtítulos en tiempo real**: habla y lee grandes líneas en vivo, sesiones guardadas en automático, exporta SRT/VTT/TXT. El reconocimiento usa la voz integrada del navegador; todo queda en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 🎙 En vivo: grandes líneas en tiempo real mientras hablas, multi-idioma
- 💾 Sesiones guardadas en automático al detener, con texto completo
- 📄 Exporta en un clic: SRT, VTT, TXT
- 🎨 Estilos: tamaño de texto, líneas visibles
- 🌐 5 idiomas UI, cero dependencias, instalable, offline-first

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-SottotitoliLive.git
cd BoduareLabs-NEW-SottotitoliLive
```

1. Abre `index.html` (o `python3 server.py`), permite el micrófono.
2. En vivo: elige el idioma, pulsa Iniciar, habla.
3. Detén: la sesión se guarda sola; reábrela desde Sesiones para exportar.

## Privacidad

Todo queda en tu dispositivo (localStorage). El reconocimiento usa la voz integrada del navegador. La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
