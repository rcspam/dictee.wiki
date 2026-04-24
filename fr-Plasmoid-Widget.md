🌐 Langue : [English](Plasmoid-Widget) | **Français**

# Widget Plasmoid

Le **plasmoid KDE Plasma 6** de dictée est un widget natif que vous ajoutez à un panneau ou au bureau. Il offre une dictée en un clic, une visualisation audio en temps réel avec **5 styles d'animation**, des sélecteurs rapides pour la source audio / le backend ASR / le moteur de traduction / la langue cible, trois boutons d'action (dictée / traduction / meeting) et trois toggles (LLM / Contexte / Short).

Tout changement fait dans le plasmoid est répercuté instantanément dans l'[icône systray](fr-Tray-Icon) et dans la commande shell `dictee` — choisissez l'interface que vous préférez, elles restent synchronisées.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/plasmoid_1.3.png" alt="Plasmoid — panneau et popup" width="720">
</p>

## Table des matières
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Ajouter au panneau ou au bureau](#ajouter-au-panneau-ou-au-bureau)
- [Représentation compacte vs complète](#représentation-compacte-vs-complète)
- [5 styles d'animation](#5-styles-danimation)
- [Sélecteurs : audio / ASR / traduction / langue](#selectors)
- [Toggles LLM / Contexte / Short](#toggles-llm--contexte--short)
- [Configuration](#configuration)
- [Dépannage](#dépannage)

---

## Prérequis

- **KDE Plasma 6** (6.0 ou plus récent) — Plasma 5 n'est pas supporté ; utilisez l'[icône systray](fr-Tray-Icon) à la place
- Binaire principal `dictee` installé (voir [Installation](fr-Installation))

---

## Installation

Le plasmoid est livré avec le paquet principal de dictée — si vous avez déjà installé dictée, il est là :

```bash
# Debian / Ubuntu
sudo apt install ./dictee-cuda_1.3.0_amd64.deb

# Fedora
sudo dnf install ./dictee-cuda-1.3.0-1.x86_64.rpm

# Arch
makepkg -si
```

Plasmoid seul, sans le reste de dictée (RPM Fedora, ou le fichier `.plasmoid` brut utilisable sur n'importe quelle distro avec Plasma 6) :

```bash
# Fedora
sudo dnf install ./dictee-plasmoid-1.3.0-1.noarch.rpm

# Toute distro avec KDE Plasma 6
kpackagetool6 -t Plasma/Applet -i ./dictee.plasmoid
```

Pour désinstaller le plasmoid standalone :

```bash
kpackagetool6 -t Plasma/Applet -r com.github.rcspam.dictee
```

---

## Ajouter au panneau ou au bureau

1. Clic droit sur un **panneau** ou une **zone de bureau** vide
2. **Ajouter des widgets…**
3. Chercher **« Dictée »**
4. Glisser sur le panneau ou cliquer

Le widget apparaît sous forme **compacte** sur les panneaux (icône circulaire avec couleur d'état) et en **popup** complet quand on clique dessus.

---

## Représentation compacte vs complète

### Représentation compacte

- **Icône circulaire** (microphone) avec code couleur :
  - Gris : inactif (daemon prêt, pas de dictée)
  - Vert : enregistrement
  - Bleu : transcription
  - Orange : configuration nécessaire (premier lancement)
  - Rouge : daemon offline
- **Tooltip** au survol affiche le backend actuel et le raccourci
- **Clic** → ouvre le popup complet

### Représentation complète (popup)

Trois **boutons d'action** principaux (chacun avec un libellé qui change selon l'état et une pastille rouge clignotante pendant l'enregistrement) :

- 🎙 **Dictée** → **Stop** pendant l'enregistrement
- 🌐 **Traduire** → **Stop** pendant l'enregistrement
- 👥 **Meeting** → **Démarrer meeting** quand prêt → **Arrêter meeting** pendant l'enregistrement (nécessite le modèle Sortformer pour la diarisation)

Trois **toggles** (voir la [section dédiée](#toggles-llm--contexte--short) plus bas pour les détails) :

- 🤖 **LLM** — active/désactive le post-traitement Ollama (correction grammaticale et orthographique)
- 🎧 **Contexte** — accumule l'audio des dictées précédentes pour améliorer la reconnaissance des mots courts ou techniques
- 🔒 **Short** — conserve la casse utilisateur pour les acronymes

Contrôles additionnels dans le popup :

- Grand indicateur d'état animé avec le [style d'animation](#5-styles-danimation) choisi
- Combo **source audio** — choisit le micro, le monitor ou l'application à enregistrer
- Combo **backend ASR** — Parakeet / Canary / Vosk / Whisper (grisé si non installé)
- Combo **moteur de traduction** — Google / Bing / Ollama / LibreTranslate (désactivé quand l'ASR est Canary, qui traduit nativement)
- Combo **langue cible** — utilisée uniquement par le bouton 🌐 Traduire
- 📁 **Transcrire un fichier** — ouvre un fichier audio à transcrire
- ⚙ **Configurer Dictée** — lance `dictee-setup` (bordure orange si pas encore configuré)
- ↻ **Reset** (rouge) — arrête tous les processus et redémarre le daemon
- 👁 Toggle **Aperçu** — aperçu temps réel de l'animation micro
- **Slider de volume** micro et indicateur de mute sur le côté droit

Le popup se ferme automatiquement quand vous déclenchez une dictée, ou quand vous cliquez à l'extérieur.

---

## 5 styles d'animation

Pendant l'enregistrement, le widget affiche une visualisation audio en temps réel. Cinq styles livrés :

| Style | Aperçu | Description | Défaut |
|-------|--------|-------------|--------|
| **Bars** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-bars.svg" width="80"> | Barres verticales réagissant à l'amplitude audio | ⭐ défaut |
| **Wave** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-wave.svg" width="80"> | Onde sinusoïdale qui pulse avec le volume | |
| **Pulse** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-pulse.svg" width="80"> | Cercle unique qui grandit/rétrécit sur les pics de volume | |
| **Dots** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-dots.svg" width="80"> | Rangée de points avec luminosités individuelles | |
| **Waveform** | <img src="https://raw.githubusercontent.com/rcspam/dictee/master/plasmoid/assets/anim-waveform.svg" width="80"> | Forme d'onde d'amplitude défilante (style oscilloscope) | |

Chaque style a ses propres réglages (sensibilité, couleurs, taille, vitesse) — ajustez-les via clic droit → **Configurer Dictée…**.

---

<a id="selectors"></a>
## Sélecteurs : audio / ASR / traduction / langue

Le popup expose quatre combos, tous appliquant leurs changements à la volée (pas de redémarrage) :

- **Source audio** — choisit le périphérique d'enregistrement. La liste vient de PipeWire/PulseAudio et inclut les micros physiques, les sources monitor (pour capturer le son système) et les applications individuelles.
- **Backend ASR** — Parakeet, Canary, Vosk ou Whisper. Seuls les backends installés sont activés ; les autres sont grisés. Chaque backend a sa propre couverture linguistique (25 langues pour Parakeet, 4 pour Canary, 99 pour Whisper, 20+ pour Vosk).
- **Moteur de traduction** — Google, Bing, Ollama ou LibreTranslate. Désactivé quand le backend ASR est Canary (Canary traduit nativement, aucun moteur externe n'est nécessaire). Bordure rouge si LibreTranslate ou Ollama n'est pas démarré.
- **Langue cible** — la langue dans laquelle le bouton 🌐 Traduire traduit. La liste est rafraîchie en fonction du moteur de traduction actif.

La langue source utilisée par le backend ASR se règle via la combo de `dictee-setup`, pas par ce popup.

---

## Toggles LLM / Contexte / Short

Trois interrupteurs dans le popup :

- 🤖 **LLM** — contourne le post-traitement Ollama quand désactivé (correction grammaticale et orthographique)
- 🎧 **Contexte** — accumule l'audio des dictées précédentes pour améliorer la reconnaissance des mots courts ou techniques
- 🔒 **Short** — conserve la casse utilisateur pour les acronymes (s'applique aux pipelines normal et traduction)

Basculez-les depuis n'importe où (plasmoid, tray, CLI `dictee`) et le changement se propage instantanément aux autres interfaces.

La diarisation (Meeting) n'est **pas** un toggle — elle se déclenche via le bouton d'action Meeting pour une seule session d'enregistrement.

---

## Configuration

Deux points d'entrée, qui font des choses différentes :

- Le bouton **⚙ Configurer Dictée** dans le popup lance `dictee-setup` — c'est là qu'on configure le backend ASR, le moteur de traduction, le modèle LLM et le raccourci clavier.
- **Clic droit sur le widget → Configurer Dictée…** ouvre la page de réglages propre au widget, où vous choisissez le style d'animation et ajustez son apparence (couleurs, taille, sensibilité, vitesse).

Les changements s'appliquent en direct dans les deux cas — pas de redémarrage nécessaire.

---

## Démo animée

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/demo-plasmoid-v2.gif" alt="Plasmoid en action" width="720">
</p>

## Dépannage

- **Widget absent de la liste « Ajouter des widgets… »** — reconnectez-vous à Plasma (ou lancez `kquitapp6 plasmashell && kstart plasmashell`) et cherchez à nouveau « Dictée ».
- **Animation saccadée sur iGPU Intel** — basculez sur le style **Dots** ou **Pulse**, plus légers que Bars ou Waveform.
- **Popup affiche « Configuration nécessaire » (orange)** — cliquez sur le bouton **⚙ Configurer Dictée** pour lancer `dictee-setup` et finir l'assistant de premier lancement.
- **Daemon affiché offline (rouge)** — cliquez sur le bouton **↻ Reset** dans le popup pour redémarrer les services de dictée.

Plus d'aide : [Dépannage](fr-Troubleshooting#plasmoid-non-visible).

---

## Étapes suivantes

- [Tray-Icon](fr-Tray-Icon) — UI alternative pour bureaux non-KDE
- [Keyboard-Shortcuts](fr-Keyboard-Shortcuts) — associer les touches de dictée
