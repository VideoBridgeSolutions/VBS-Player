# VBS Player

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

**Lecteur vidéo de régie pour le direct — conduite de cues, STANDBY et GO, sorties PGM, PVW, multiview et compteur.**
**Video playback for live control rooms — cue list, STANDBY and GO, PGM, PVW, multiview and countdown outputs.**

Windows 10 / 11 (x64) · macOS 12 ou plus (Apple Silicon & Intel) · par / by [Video Bridge Solutions](https://videobridgesolutions.com)

---

## 🇫🇷 Français

> **Version de test.** VBS Player est en cours de validation. Ne l'utilisez pas seul en exploitation sans solution de secours.

### Télécharger

Toutes les versions : **[Releases](https://github.com/VideoBridgeSolutions/VBS-Player/releases)** (la plus récente en haut ; les versions de test sont marquées « Pre-release »)

| Système | Fichier |
| --- | --- |
| Windows (x64) | `VBS-Player-<version>-Windows-x64-Setup.exe` |
| Mac Apple Silicon (M1 et suivants) | `VBS-Player-<version>-macOS-arm64.dmg` |
| Mac Intel | `VBS-Player-<version>-macOS-x64.dmg` |
| Manuel utilisateur (français) | `VBS_Player_Manuel_v<version>_FR.pdf` |

- **Windows** : lancez l'installeur. Si SmartScreen s'affiche : « Informations complémentaires » puis « Exécuter quand même ».
- **Mac** : ouvrez le DMG et glissez « VBS Player » dans « Applications ». L'application est signée et notarisée par Apple.
- Rien d'autre à installer : .NET et FFmpeg sont inclus.

### Ce que fait VBS Player

L'opérateur prépare une conduite de cues, met la suivante en STANDBY et l'envoie à l'antenne d'un GO, avec ou sans fondu.

- **Conduite** : plusieurs playlists (conduite linéaire, jingles instantanés, boucles d'attente), groupes de cues, notes, marqueurs, enchaînements.
- **Antenne** : STANDBY préchargé, GO en MIX ou FADE, CUT, fin de média au choix sur chaque cue (image, noir, boucle, enchaîne), pré-écoute PVW indépendante.
- **Sorties** : PGM, second PGM, PVW, multiview et compteur pour le plateau, mire.
- **Calage** : keystone 4 coins ou grille, zones, masques par cue et par sortie.
- **Médias** : vérification à l'import (prêt pour le direct ou à optimiser), conversion intégrée, lecture du HAP et des couches alpha.
- **Pilotage** : API HTTP, OSC, Bitfocus Companion ; actions OSC et HTTP au GO, à la fin ou sur un marqueur ; horaires.
- **Sécurité** : MUET, NOIR, MIRE, mode DIRECT qui verrouille l'édition, enregistrement automatique du show.

### Licence

Essai complet de 15 jours. Ensuite, une licence (2 machines, valable 60 jours hors ligne). La licence n'est vérifiée qu'au lancement : un show en cours n'est jamais interrompu. Contact : [videobridgesolutions.com](https://videobridgesolutions.com).

### Documentation

- Manuel utilisateur (PDF) : joint à chaque [release](https://github.com/VideoBridgeSolutions/VBS-Player/releases).
- Notes de version : chaque [release](https://github.com/VideoBridgeSolutions/VBS-Player/releases) et le dossier [`releases/`](releases/).

### Signaler un bug

Dans VBS Player : **Réglages › Diagnostic › Rapports de bug**, puis « Enregistrer le ZIP… ». Le ZIP contient le rapport système et les journaux récents, jamais vos médias.

Ouvrez ensuite un [ticket](https://github.com/VideoBridgeSolutions/VBS-Player/issues/new/choose) (modèle « Bug ») ou écrivez dans le groupe WhatsApp des testeurs, avec la version, le système, ce qui s'est passé, une capture et ce ZIP. À défaut, le journal du jour se trouve ici :

- Windows : `%LOCALAPPDATA%\VideoBridgeSolutions\VBS Player\logs`
- Mac : `~/Library/Application Support/VideoBridgeSolutions/VBS Player/logs`

---

## 🇬🇧 English

> **Test version.** VBS Player is still being validated. Do not use it alone on a live show without a fallback.

### Download

All versions: **[Releases](https://github.com/VideoBridgeSolutions/VBS-Player/releases)** (newest at the top; test versions are marked "Pre-release")

| System | File |
| --- | --- |
| Windows (x64) | `VBS-Player-<version>-Windows-x64-Setup.exe` |
| Mac Apple Silicon (M1 and later) | `VBS-Player-<version>-macOS-arm64.dmg` |
| Mac Intel | `VBS-Player-<version>-macOS-x64.dmg` |
| User manual (French) | `VBS_Player_Manuel_v<version>_FR.pdf` |

- **Windows**: run the installer. If SmartScreen shows up: "More info" then "Run anyway".
- **Mac**: open the DMG and drag "VBS Player" to "Applications". The app is signed and notarized by Apple.
- Nothing else to install: .NET and FFmpeg are included.

### What VBS Player does

The operator prepares a cue list, puts the next cue in STANDBY and sends it on air with GO, with or without a fade.

- **Cue list**: several playlists (linear running order, instant jingles, waiting loops), cue groups, notes, markers, auto-follow.
- **On air**: preloaded STANDBY, GO with MIX or FADE, CUT, end-of-media behaviour per cue (hold, black, loop, follow), independent PVW preview.
- **Outputs**: PGM, second PGM, PVW, multiview and a countdown for the stage, test pattern.
- **Alignment**: 4-corner or grid keystone, zones, masks per cue and per output.
- **Media**: checked on import (ready for live or to be optimised), built-in conversion, HAP and alpha playback.
- **Control**: HTTP API, OSC, Bitfocus Companion; OSC and HTTP actions on GO, at the end or on a marker; schedules.
- **Safety**: MUTE, BLACK, PATTERN, a DIRECT mode that locks editing, automatic show saving.

The interface is available in French and English. The user manual is in French for now.

### License

Full 15-day trial. Then a license (2 machines, valid 60 days offline). The license is checked at launch only: a running show is never interrupted. Contact: [videobridgesolutions.com](https://videobridgesolutions.com).

### Report a bug

In VBS Player: **Settings › Diagnostics › Bug reports**, then "Save the ZIP…". The ZIP holds the system report and recent logs, never your media.

Then open an [issue](https://github.com/VideoBridgeSolutions/VBS-Player/issues/new/choose) ("Bug" template) or post in the testers' WhatsApp group, with the version, the system, what happened, a screenshot and that ZIP (log paths above).

---

© Video Bridge Solutions. Logiciel propriétaire, tous droits réservés. Proprietary software, all rights reserved.
