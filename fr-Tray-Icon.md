🌐 Langue : [English](Tray-Icon) | **Français**

# Icône Systray

L'**icône systray de dictée** (`dictee-tray`) est un service d'arrière-plan PyQt6 qui fournit les mêmes fonctionnalités que le [Plasmoid-Widget](fr-Plasmoid-Widget) sur les **bureaux non-KDE** : GNOME, XFCE, Cinnamon, Sway, Hyprland — partout où un protocole de barre d'état est disponible.

Sur **KDE Plasma** le tray s'intègre via **StatusNotifierItem (SNI)**. Sur **GNOME/Ubuntu** il retombe sur **AppIndicator3** (auto-détecté au démarrage). Les deux modes supportent le tracking automatique du thème clair/sombre et matchent les fonctionnalités du plasmoid point par point.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/tray_1.3.png" alt="Icône systray avec menu contextuel ouvert" width="360">
</p>

## Table des matières
- [Quand utiliser le tray vs le plasmoid](#quand-utiliser-le-tray-vs-le-plasmoid)
- [Installation](#installation)
- [Lancement](#lancement)
- [Autostart comme service systemd utilisateur](#autostart-comme-service-systemd-utilisateur)
- [Structure du menu](#structure-du-menu)
- [Icônes d'état](#icônes-détat)
- [Détection thème (clair/sombre)](#détection-thème)
- [GNOME / Ubuntu (AppIndicator3)](#gnome--ubuntu-appindicator3)
- [Window managers en mosaïque](#window-managers-en-mosaïque)
- [Synchronisation cross-process avec le plasmoid](#synchronisation-cross-process)
- [Problèmes connus](#problèmes-connus)

---

## Quand utiliser le tray vs le plasmoid

| Bureau | Recommandé | Pourquoi |
|--------|-----------|----------|
| KDE Plasma 6 | [Plasmoid-Widget](fr-Plasmoid-Widget) | QML natif, popup rich d'animations |
| KDE Plasma 5 | Tray | Pas de plasmoid Plasma 5 en v1.3 |
| GNOME (avec extensions) | Tray | Fallback AppIndicator3 marche |
| GNOME (sans extensions) | Tray via [Top Icons Plus](https://extensions.gnome.org/extension/1031/topicons/) | `dictee-tray` nu nécessite une zone d'état |
| XFCE / Cinnamon / MATE | Tray | Support SNI / AppIndicator natif |
| Sway / i3 / Hyprland | Tray via module SNI [waybar](https://github.com/Alexays/Waybar) | Ou utiliser exclusivement les raccourcis clavier |
| LXDE / LXQt | Tray | Utilise `xembed-sni-proxy` sur Qt 6 |

Les deux peuvent **coexister** — lancer plasmoid + tray sur la même session KDE duplique simplement les indicateurs d'état. Choisissez-en un.

---

## Installation

L'icône systray est livrée avec le paquet principal de dictée :

```bash
sudo apt install ./dictee-cuda_1.3.0_amd64.deb
# ou
sudo dnf install ./dictee-cuda-1.3.0-1.x86_64.rpm
```

Pas de paquet standalone — le tray est livré avec le binaire principal.

---

## Lancement

**Manuel :**

```bash
dictee-tray &
```

Ctrl+C dans le terminal ou clic droit sur l'icône tray → **Quitter** pour arrêter.

---

## Autostart comme service systemd utilisateur

Une unité systemd est livrée à `/usr/lib/systemd/user/dictee-tray.service` :

```ini
[Unit]
Description=Dictée Tray Icon
After=dictee.service dictee-vosk.service dictee-whisper.service dictee-canary.service
BindsTo=graphical-session.target

[Service]
Type=simple
ExecStart=/usr/bin/dictee-tray
Restart=on-failure
RestartSec=3

[Install]
WantedBy=graphical-session.target
```

**Activer au démarrage de session :**

```bash
systemctl --user enable --now dictee-tray
```

**Désactiver :**

```bash
systemctl --user disable --now dictee-tray
```

Démarrer depuis graphical-session.target signifie que le tray apparaît **seulement après que votre bureau est pleinement chargé** — pas de race avec l'init du panneau/shell.

---

## Structure du menu

Clic gauche sur l'icône tray déclenche une **dictée immédiate** (équivalent à presser votre raccourci). Clic du milieu **annule** un enregistrement en cours.

Clic droit ouvre un menu contextuel :

```
┌─ Dicter
├─ Dicter + Traduire
├─ Annuler
├─────────────
├─ Backend ASR ▸
│    ├─ ◉ Parakeet-TDT
│    ├─ ○ Canary-1B
│    ├─ ○ faster-whisper
│    └─ ○ Vosk
├─ Backend de traduction ▸
│    ├─ ◉ Google
│    ├─ ○ Bing
│    ├─ ○ LibreTranslate
│    └─ ○ Ollama
├─ Langue cible ▸ (dynamique, par backend)
├─────────────
├─ ☐ Correction LLM
├─ ☐ Short-text keepcaps
├─ ☐ Mode Meeting (diarisation)
├─────────────
├─ Ouvrir l'assistant de configuration
├─ Daemon ▸
│    ├─ Redémarrer
│    ├─ État
│    └─ Afficher les logs
├─ À propos de Dictée
└─ Quitter
```

Tous les changements de backend déclenchent `dictee-switch-backend` en coulisse — pas de redémarrage de service nécessaire.

---

## Icônes d'état

L'icône reflète l'état du daemon en temps réel. Toutes les icônes sont des **SVG personnalisés représentant la perruche parakeet** (pas des émojis) livrées dans `/usr/share/dictee/icons/` :

| État | Thème clair | Thème sombre | Fichier SVG | Signification |
|------|-------------|--------------|-------------|---------------|
| Prêt (inactif) | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-active.svg" width="40"> | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-active-dark.svg" width="40"> | `parakeet-active(.svg/-dark.svg)` | Daemon prêt, pas de dictée |
| Enregistrement | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-recording.svg" width="40"> | *(idem)* | `parakeet-recording.svg` | Audio en capture |
| Transcription | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-transcribing.svg" width="40"> | *(idem)* | `parakeet-transcribing.svg` | Inférence modèle en cours |
| Diarisation (meeting) | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-diarize.svg" width="40"> | *(idem)* | `parakeet-diarize.svg` | Mode Meeting actif |
| Non actif | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-inactive.svg" width="40"> | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-inactive-dark.svg" width="40"> | `parakeet-inactive(.svg/-dark.svg)` | Daemon arrêté |
| Offline | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/icons/parakeet-offline.svg" width="40"> | *(idem)* | `parakeet-offline.svg` | Daemon indisponible |

Le tray choisit la variante `-dark` automatiquement selon le thème détecté (active + inactive livrent les deux variantes ; les autres états utilisent une icône unique theme-neutral).

---

## Détection thème

`dictee-tray` utilise `QPalette` pour détecter le thème du bureau au démarrage :

```python
palette = QApplication.palette()
bg = palette.color(QPalette.ColorRole.Window)
is_dark = (bg.lightness() < 128)
```

Il écoute aussi `paletteChanged` pour basculer les icônes en direct si vous changez de thème en cours de session.

Pour KDE Plasma spécifiquement, une vérification secondaire lit `kdeglobals` pour `ColorScheme` — plus robuste que `QPalette` sur les sessions fraîches où les défauts de palette ne sont pas initialisés (fix en v1.3-rc1).

---

## GNOME / Ubuntu (AppIndicator3)

GNOME Shell a retiré le support natif du system tray en version 3.26 (2017). Pour que `dictee-tray` apparaisse il faut **une** de ces options :

- **Ubuntu 22.04 / 24.04** : extension `AppIndicator` préinstallée — marche out of the box
- **Fedora GNOME** : installer l'extension [AppIndicator and KStatusNotifierItem Support](https://extensions.gnome.org/extension/615/appindicator-support/)
- **Autres distros GNOME** : même extension via [extensions.gnome.org](https://extensions.gnome.org)

`dictee-tray` auto-détecte AppIndicator3 via `python3-pyqt6.qtsvg` + `gir1.2-ayatanaappindicator3-0.1` et l'utilise de façon transparente. Si l'extension manque vous verrez un warning console au démarrage.

---

## Window managers en mosaïque

Sway / i3 / Hyprland n'ont pas de system tray par défaut. Deux options :

### Option A — waybar avec module SNI

Ajouter dans `~/.config/waybar/config.jsonc` :

```jsonc
{
  "modules-right": ["tray", "pulseaudio", "clock"],
  "tray": {
    "icon-size": 21,
    "spacing": 10
  }
}
```

Puis `systemctl --user enable --now dictee-tray` — l'icône apparaît dans waybar.

### Option B — sans tray, clavier seulement

Si vous ne voulez pas de tray sur votre setup minimal, sautez complètement `dictee-tray` et reposez-vous sur :

- Raccourcis clavier pour dicter / traduire / annuler (voir [Keyboard-Shortcuts](fr-Keyboard-Shortcuts))
- CLI `dictee-switch-backend` pour changer de backend
- GUI `dictee-setup` pour reconfiguration occasionnelle

Parfaitement fonctionnel — le tray est de la commodité, pas une obligation.

---

## Synchronisation cross-process

Même mécanisme que le plasmoid : `QFileSystemWatcher` sur `/dev/shm/.dictee_state*`. Les changements faits dans le tray (changement backend, toggle flip) se propagent au plasmoid en **< 50 ms** sur un kernel typique.

Voir [Plasmoid-Widget#synchronisation-cross-process](fr-Plasmoid-Widget#synchronisation-cross-process) pour le mécanisme complet.

---

## Problèmes connus

### Icône manquante sur install GNOME fraîche

Installer l'extension AppIndicator depuis [extensions.gnome.org](https://extensions.gnome.org/extension/615/appindicator-support/) et recharger GNOME Shell (`Alt+F2`, `r`, Entrée sur Xorg ; se déconnecter/reconnecter sur Wayland).

### KDE remplace l'ID de notification lors de réutilisation

Corrigé en v1.3-beta4. Les versions antérieures pouvaient laisser fuir des notifications "fantômes" quand KDE ignorait `replace-id` sur des notifications expirées. Le fix utilise `timeout=0` + appel D-Bus explicite `CloseNotification`.

### SNI sur Qt 6.x nécessite `xdg-desktop-portal`

Si l'icône tray n'apparaît pas sur KDE / Sway :

```bash
sudo apt install xdg-desktop-portal xdg-desktop-portal-kde  # ou -gnome, -wlr
```

---

## Étapes suivantes

- [Plasmoid-Widget](fr-Plasmoid-Widget) — alternative KDE-native
- [Keyboard-Shortcuts](fr-Keyboard-Shortcuts) — marche avec ou sans le tray
- [CLI-Reference](fr-CLI-Reference#dictee-tray) — toutes les options ligne de commande
- [Troubleshooting](fr-Troubleshooting#tray-gnome-manquant) — fixes icône tray manquante
