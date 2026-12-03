[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ SottotitoliLive

![SottotitoliLive: Parle, lis grandes lignes live, exporte](docs/screenshot-sottotitolilive-fr.png)

![Démo SottotitoliLive : direct, temps réel, styles, sauvegarde — pas à pas](docs/demo-sottotitolilive-fr.gif)

Web app pour **sous-titres en temps réel** : parle et lis de grandes lignes live, sessions sauvées en auto, export SRT/VTT/TXT. La reco utilise la voix intégrée du navigateur ; tout reste sur ton appareil. Tourne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 🎙 En direct : grandes lignes en temps réel pendant que tu parles, multilingue
- 💾 Sessions sauvées en auto à l’arrêt, avec texte complet
- 📄 Export en un clic : SRT, VTT, TXT
- 🎨 Styles : taille du texte, lignes visibles
- 🌐 5 langues UI, zéro dépendance, installable, offline-first

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-SottotitoliLive.git
cd BoduareLabs-NEW-SottotitoliLive
```

1. Ouvre `index.html` (ou `python3 server.py`), autorise le micro.
2. En direct : choisis la langue, appuie sur Démarrer, parle.
3. Arrête : la session se sauve seule ; rouvre-la depuis Sessions pour exporter.

## Confidentialité

Tout reste sur ton appareil (localStorage). La reco utilise la voix intégrée du navigateur. La doc interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
