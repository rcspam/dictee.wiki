🌐 Langue : [English](Plasmoid-Widget) | **Français**

# Widget Plasmoid

```mermaid
flowchart LR
    U["👤 Clic utilisateur"] --> P["Plasmoid (QML)"]
    P -- "écrit" --> S["/dev/shm/.dictee_state_UID"]
    S -- "inotify watch" --> T["Icône tray (PyQt6)"]
    S -- "inotify watch" --> C["dictee (shell)"]
    T -- "reflète l'état" --> U
    P -- "reflète l'état" --> U
    C -- "déclenche" --> D["transcribe-daemon (Rust)"]
```

Le **plasmoid KDE Plasma 6** de dictée est un widget QML natif que vous ajoutez à un panneau ou au bureau. Il offre un start/stop de dictée en un clic, un retour visuel d'enregistrement/transcription avec **5 styles d'animation**, un sélecteur de langue, et des toggles directs pour la correction LLM, le mode short-text et le mode meeting (diarisation).

Il partage l'état en temps réel avec l'[icône systray](Tray-Icon-fr) et la commande shell `dictee` via un watcher de système de fichiers sur `/dev/shm/.dictee_state`, donc tout changement fait dans le plasmoid se reflète instantanément dans toutes les interfaces (synchronisation cross-process introduite en v1.3).

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/plasmoid_1.3.png" alt="Plasmoid — panneau et popup" width="720">
</p>

## Table des matières
- [Prérequis](#prérequis)
- [Installation depuis le paquet](#installation-depuis-le-paquet)
- [Installation manuelle depuis tarball](#installation-manuelle-depuis-tarball)
- [Ajouter au panneau ou au bureau](#ajouter-au-panneau-ou-au-bureau)
- [Représentation compacte vs complète](#représentation-compacte-vs-complète)
- [5 styles d'animation](#5-styles-danimation)
- [Sélecteur de langue](#sélecteur-de-langue)
- [Toggles LLM / Short / Meeting](#toggles-llm--short--meeting)
- [Synchronisation cross-process avec le tray](#synchronisation-cross-process)
- [Détection thème clair/sombre](#détection-thème-clairsombre)
- [Page de configuration](#page-de-configuration)
- [Défauts connus](#défauts-connus)

---

## Prérequis

- **KDE Plasma 6** (6.0 ou plus récent)
- Paquet `dictee-plasmoid` installé (livré avec le `.deb`/`.rpm` principal, aussi standalone)
- Binaire principal `dictee` disponible dans `PATH`
- Runtime QML et `plasma-framework6` (installés automatiquement par le `.deb`)

Plasma 5 n'est **pas supporté** en v1.3. Les utilisateurs encore sur Plasma 5 peuvent utiliser l'[icône systray](Tray-Icon-fr) à la place (PyQt6, fonctionne partout).

---

## Installation depuis le paquet

Le plasmoid est livré avec le paquet principal de dictée :

```bash
# Debian / Ubuntu
sudo apt install ./dictee-cuda_1.3.0_amd64.deb   # plasmoid inclus

# Fedora
sudo dnf install ./dictee-cuda-1.3.0-1.x86_64.rpm

# Arch
makepkg -si
```

Un **paquet standalone** est aussi publié (pour les utilisateurs qui ne veulent que le plasmoid) :

```bash
sudo apt install ./dictee-plasmoid_1.3.0_all.deb
```

---

## Installation manuelle depuis tarball

Si vous avez compilé depuis les sources ou voulez installer sans toucher aux chemins système :

```bash
# Installer dans le répertoire Plasma de l'utilisateur
kpackagetool6 -t Plasma/Applet -i /usr/share/dictee/dictee.plasmoid

# ou, si vous avez seulement le tarball
tar xzf dictee-plasmoid_1.3.0.tar.gz
kpackagetool6 -t Plasma/Applet -i ./dictee-plasmoid_1.3.0
```

Désinstallation :

```bash
kpackagetool6 -t Plasma/Applet -r com.github.rcspam.dictee
```

---

## Ajouter au panneau ou au bureau

1. Clic droit sur un **panneau** ou une **zone de bureau** vide
2. **Ajouter des widgets…**
3. Chercher **« Dictée »**
4. Glisser sur le panneau ou cliquer

Le widget apparaît sous forme **compacte** sur les panneaux (icône circulaire avec couleur d'état) et en **popup** complet quand cliqué.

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

Affiche :

- Grand indicateur d'état animé avec le [style d'animation](#5-styles-danimation) choisi
- Combo box **langue courante** (langue source pour le backend ASR)
- **Boutons d'action** :
  - 🎙 Dicter (action principale)
  - 🌐 Dicter + Traduire
  - ⏹ Annuler (pendant l'enregistrement)
- **Toggles** :
  - 🤖 Correction LLM on/off
  - 🔒 Short-text keepcaps on/off
  - 👥 Mode Meeting (diarisation) on/off
- **Icône paramètres** → ouvre la page de configuration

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

Les cinq styles supportent :

- **Enveloppe Hanning** (shape + fréquence centrale) — animation plus douce, moins saccadée
- **Courbe de sensibilité par style** — tuner la réactivité au volume faible vs fort
- **Gradients de couleur** — blend entre deux couleurs du thème Plasma
- **Fine-tuning** — nombre de barres, espacement, rayon, vitesse d'animation

La configuration est par style (chacun a sa section dans la page de configuration).

---

## Sélecteur de langue

Une combo box compacte dans le popup vous laisse changer la **langue source** à la volée :

- Les changements prennent effet à la prochaine dictée (pas de redémarrage nécessaire)
- 25 langues pour Parakeet, 4 pour Canary, 99 pour Whisper, 20+ pour Vosk
- Liste dynamique — récupérée depuis `dictee-translate-langs <backend>` (matche exactement l'assistant de configuration)
- Largeur forcée à 6 gridUnits pour que les codes à 5 caractères (`pt-BR`, `zh-CN`) ne soient pas elidés

Le sélecteur respecte le **support linguistique du backend ASR** — si vous basculez sur Canary, la liste rétrécit à EN/DE/ES/FR.

---

## Toggles LLM / Short / Meeting

Trois interrupteurs exposés directement dans le popup (nouveau en v1.3) :

- 🤖 **Correction LLM** — contourne le post-traitement Ollama quand désactivé
- 🔒 **Short-text keepcaps** — préserve la capitalisation utilisateur pour les acronymes
- 👥 **Mode Meeting** — bascule l'ASR sur le daemon diarisation-aware

Ces toggles **persistent cross-process** : changer le toggle LLM dans le plasmoid le bascule dans le tray et dans `dictee.conf` simultanément (via le watcher `/dev/shm/.dictee_state`). Voir [Synchronisation cross-process](#synchronisation-cross-process) ci-dessous.

---

## Synchronisation cross-process

L'état est stocké dans trois fichiers sous `/dev/shm` (tmpfs) avec un `QFileSystemWatcher` sur chacun :

```
/dev/shm/.dictee_state              # statut : idle | recording | transcribing | offline
/dev/shm/.dictee_state.lock         # coordination flock pour les écritures concurrentes
/dev/shm/.dictee_toggles             # état LLM/Short/Meeting (key=value)
```

Sûr en multi-utilisateur : un suffixe UID est ajouté aux noms de fichiers (`/dev/shm/.dictee_state_1000` pour l'utilisateur 1000), introduit en v1.3-beta1 pour empêcher les systèmes multi-utilisateur de se marcher dessus.

Les trois interfaces ([plasmoid](Plasmoid-Widget-fr), [tray](Tray-Icon-fr), script shell `dictee`) souscrivent et réagissent à ces fichiers. Latence d'une interface à l'autre : **< 50 ms** sur un kernel moderne avec inotify.

---

## Détection thème clair/sombre

Les couleurs du widget suivent le thème Plasma actif automatiquement. Logique de détection (dans `main.qml`) :

1. Lire `Kirigami.Theme.backgroundColor`
2. Calculer la luminosité perçue
3. Si luminosité > 127 → thème clair, sinon sombre
4. Ajuster couleurs bannière/texte en conséquence

Un second chemin couvre le cas où `Kirigami.Theme` retourne des couleurs par défaut vides (session Plasma 6 fraîche sur Fedora) : fallback sur la palette Qt, qui reflète toujours les couleurs réellement affichées.

Le fix pour "bannière sombre sur session Fedora KDE claire fraîche" a atterri en v1.3-rc1 (commit `72ec24f`).

---

## Page de configuration

Accessible via l'icône **Paramètres** du widget ou via la configuration de widget de Plasma (clic droit → **Configurer Dictée…**).

Trois onglets :

1. **Général** — sélection backend, ASR/traduction, langue, raccourci clavier
2. **Animation** — réglages par style (5 styles × ~10 paramètres chacun)
3. **Avancé** — logging debug, bouton redémarrage daemon, reset aux valeurs par défaut

Les changements s'appliquent en direct (pas de redémarrage du widget). Le bouton "Appliquer" écrit dans `~/.config/dictee.conf` et la config QML du plasmoid en même temps.

---

## Démo animée

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/demo-plasmoid-v2.gif" alt="Plasmoid en action" width="720">
</p>

## Défauts connus

### Popup ne se ferme pas sur désactivation

Corrigé en v1.3-rc1 (commit `130ab95`). Les versions antérieures pouvaient laisser le popup "orphelin" après un refactor ColumnLayout → RowLayout qui a mal placé `onVisibleChanged`. Contournement pour versions antérieures : cliquer à nouveau sur l'icône compacte pour bascule.

### Largeur dropdown élide les codes à 5 caractères

Corrigé en v1.3-rc1. Largeur du popup de la combo langue forcée à 6 gridUnits via `Component.onCompleted: popup.width = ...`. Sur versions antérieures, les codes comme `pt-BR` / `zh-CN` étaient elidés en `pt…` / `zh…`.

### Lag d'animation sur iGPU bas de gamme

Le renderer QML peut saccader sur graphiques Intel intégrés à 60 Hz. Mitigation : basculer sur le style **Dots** ou **Pulse** (moins GPU-intensifs que Bars ou Waveform), ou baisser le FPS d'animation dans la config.

---

## Étapes suivantes

- [Tray-Icon](Tray-Icon-fr) — alternative UI pour bureaux non-KDE
- [Keyboard-Shortcuts](Keyboard-Shortcuts-fr) — associer les touches de dictée
- [Troubleshooting](Troubleshooting-fr#plasmoid-non-visible) — plasmoid non visible
- [Developer-Guide](Developer-Guide-fr) — architecture source du plasmoid
