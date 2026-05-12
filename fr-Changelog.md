🌐 Langue : [English](Changelog) | **Français**

# Changelog

Cette page est un miroir des [notes de release GitHub](https://github.com/rcspam/dictee/releases) avec du contexte additionnel et des cross-links vers le wiki pour les fonctionnalités introduites dans chaque version.

Pour les artefacts de release bruts (`.deb`, `.rpm`, `.plasmoid`, tarballs), utilisez toujours la [page Releases](https://github.com/rcspam/dictee/releases). Pour les versions à venir, voir la section [Roadmap v1.4+](#roadmap-v14) au fond.

## Table des matières
- [v1.3.4 (stable)](#v134-stable)
- [v1.3.3](#v133)
- [v1.3.2](#v132)
- [v1.3.1](#v131)
- [v1.3.0](#v130)
  - [Historique des pré-releases](#historique-des-pré-releases)
- [v1.2.0](#v120)
- [v1.1.0](#v110)
- [v1.0.0](#v100)
- [Roadmap v1.4+](#roadmap-v14)

---

## v1.3.4 (stable)

Sortie **2026-05-12**. Release de correction : les fichiers longs se transcrivent correctement sur toute machine (CPU **et** GPU), `dictee-transcribe` ne mélange plus vos onglets, et plusieurs échecs silencieux affichent désormais des messages clairs.

🔗 [Page de release](https://github.com/rcspam/dictee/releases/tag/v1.3.4) · 11 assets.

### Nouveautés

- **La transcription de fichiers longs fonctionne pour tout le monde.** Avant la v1.3.4, seuls les utilisateurs CUDA pouvaient transcrire des fichiers de plus de 5 min — les utilisateurs CPU heurtaient un bug du modèle sans récupération. Désormais, tout fichier de plus de 3 minutes est automatiquement découpé en chunks et réassemblé, sur toute machine. Testé sur des keynotes jusqu'à 54 min.
- **Dictée live : une limite claire par backend ASR, plus de crash silencieux.** Certains backends ne peuvent pas gérer des enregistrements très longs (Canary manque de mémoire GPU vers 3 min, Parakeet heurte un bug du modèle à 5:20 min). Si vous enregistrez au-delà de la limite sûre (Canary 2:30, Parakeet 4:30), `dictee` arrête proprement avec une notification claire et sauvegarde votre audio dans `/tmp/dictee-long-<timestamp>.wav` pour que vous puissiez l'ouvrir dans `dictee-transcribe`. Whisper et Vosk streament nativement et restent sans cap.
- **`dictee-transcribe` : les onglets restent indépendants.** Auparavant, lancer une transcription dans un onglet pouvait écraser l'éditeur, le lecteur audio, les labels de locuteurs ou les markers timeline d'un autre onglet que vous étiez en train de relire. Chaque transcription reste désormais dans son propre onglet, même pendant que vous naviguez dans les autres.
- **Skips de traduction visibles.** Quand une traduction ne peut pas se lancer (aucune langue cible choisie, langue source identique à la cible), `dictee-transcribe` affiche désormais un message de statut rouge dans votre langue (fr / de / es / it / pt / uk) — auparavant il ne se passait rien.
- **La diarisation fonctionne avec les fichiers multilingues même quand Canary est votre backend de dictée live.** Avant, diariser un fichier dont la langue était différente de votre langue de dictée produisait du gibberish silencieusement. La diarisation utilise désormais Parakeet (détection auto multilingue) pour ces fichiers. Coût ~5–10 s de chargement modèle supplémentaire, bien mieux que du texte faux.

### Autres corrections

- **Récupération après un daemon arrêté.** Si `dictee-transcribe` arrête le daemon ASR pour libérer de la mémoire GPU et rencontre ensuite un problème, la dictée push-to-talk reprend désormais automatiquement au lieu de rester cassée jusqu'au redémarrage manuel du service.
- **Récupération après un état push-to-talk bloqué.** Si une transcription précédente a été tuée (mémoire pleine, crash, signal), appuyer à nouveau sur F9 reset désormais correctement au lieu de bloquer silencieusement toute dictée ultérieure.
- **Raccourci par défaut du cheatsheet `Maj+F9` dès l'installation.** Les nouveaux utilisateurs ont immédiatement un raccourci fonctionnel pour le cheatsheet des commandes vocales — auparavant il était shippé en « Désactivé » et nécessitait un choix manuel dans l'assistant.
- **Le warning « No GPU detected » ne fuit plus dans votre texte** quand vous tournez le paquet CUDA sur une machine sans driver NVIDIA (VM, serveur headless). La transcription, la traduction et le post-traitement restent propres.
- **Les transcriptions Whisper de fichiers de plus de ~25 min** ne timeoutent plus avant que le daemon ait fini (le timeout interne était calibré pour Parakeet, qui est ~10× plus rapide). Le changement est invisible pour les utilisateurs Parakeet / Canary.

### Installation & packaging

- **`dictee-cuda` et `dictee-plasmoid` s'installent désormais ensemble sur Debian/Ubuntu.** Auparavant `dpkg` refusait les deux à la fois car ils revendiquaient tous deux le même fichier plasmoid. Le fichier widget est désormais shippé uniquement avec les variantes cpu/cuda — `dictee-plasmoid` garde le dossier d'auto-découverte pour les installs system-wide (même structure que le rpm, qui marchait déjà).
- **L'install CUDA Arch ne télécharge plus 1,5 Go de libs NVIDIA sur une machine CPU-only.** Les autres formats (deb / rpm / tarball) sautaient déjà cette étape depuis v1.3.2 ; Arch était le dernier à rattraper.
- **Cinq paquets système manquants déclarés** (`ffmpeg`, `python3-gi`, `pkexec`, `libkf6config-bin`, `wireplumber`). L'application les utilise mais les descriptions de paquet ne les listaient pas — les fresh installs sur certaines distros manquaient des morceaux (conversion de fichiers audio, tray GNOME, prompts de privilèges, raccourcis KDE, contrôle volume micro).
- Un nouveau script d'audit interne bloque le build avant release si un paquet système manque des metadata — même classe de régression désormais attrapée au build.

### Mise à jour

- **Aucune migration de config nécessaire.** v1.3.4 lit vos réglages et modèles v1.3.3 tels quels.
- **Aucun réglage à changer pour les fichiers longs.** `dictee-transcribe` choisit automatiquement le pipeline découpé.

---

## v1.3.3

Sortie **2026-05-07**. Release de correction qui adresse les bugs silencieux sur fresh install cross-distro — particulièrement Arch où les hooks `.install` n'avaient pas le `usermod` et `python-evdev` était `optdepends`. Clôture aussi [#5](https://github.com/rcspam/dictee/issues/5) (faux positif NVIDIA sur AMD) et [#6](https://github.com/rcspam/dictee/issues/6) (persistance du toggle PP-traduction + combo de langue LibreTranslate).

🔗 [Page de release](https://github.com/rcspam/dictee/releases/tag/v1.3.3) · 9 assets.

### Ce qui est corrigé

#### Cohérence du packaging cross-distro

- **Les hooks `.install` Arch ajoutent désormais les groupes `input` / `docker`** à l'installation (postinst .deb / %post .rpm le faisaient déjà). Sans ça, les fresh installs Arch cassaient silencieusement le PTT et LibreTranslate même après un wizard réussi.
- **`python-evdev` promu en dépendance dure sur Arch** (était `optdepends` → pacman ne l'installait jamais → dictee-ptt fallback en mode raw cassé qui faisait fuiter la touche PTT vers les apps).
- **`build-rpm.sh` ne ship plus un `dictee.plasmoid` périmé** — la génération du plasmoid est désormais factorisée dans `dict_prepare_pkg_dir` (build-common.sh). Chaque builder régénère depuis la source à chaque run ; plus de skew entre deb / rpm / tarball.
- **Règle udev shippée directement en mode `0660`** — était `0620` (write-only group) qui casse l'`O_RDWR` open de `python-evdev`. Drop-in `81-dictee-uinput.rules` ajouté sur Arch où la règle `0620` du paquet AUR `dotool` était restaurée à chaque upgrade.
- **Venv post-traitement (`text2num`) créé en mode tarball aussi** — manquait.
- **install.sh prompte pour installer Docker sur Arch** quand LibreTranslate est sélectionné.

#### Plasmoïde

- **`docker inspect` wrappé via `sg docker`** pour que l'indicateur LT reste juste quand plasmashell n'a pas encore rafraîchi son set de groupes (typique juste après le premier install).
- **Combo de langue LibreTranslate peuplé même quand `DICTEE_LIBRETRANSLATE_LANGS` est vide** — fallback : query l'API `/languages` du container à `localhost:5000`.

#### Wizard de configuration

- **Détection NVIDIA stricte** — utilise `nvidia-smi --query-gpu` directement (avec `FileNotFoundError` attrapé), plus dupé par `/sys/class/drm/card*/device/mem_info_vram_total` qui retourne la VRAM AMD > 0. Clôture [#5](https://github.com/rcspam/dictee/issues/5).
- **Toggle « Activer le PP pour la traduction » persiste** entre Apply / reload — lisait la mauvaise variable au démarrage. Clôture [#6](https://github.com/rcspam/dictee/issues/6) (partie 1).
- **`_docker_use_sg` auto-détecté** au démarrage, plus uniquement après un clic sur Setup Docker.

#### Binaire dictee

- **`dotool` wrappé via `sg input`** quand lancé depuis un parent shell aux groupes périmés (bouton Dictate plasmoïde, clic tray, CLI manuel). Le service `dictee-ptt.service` avait déjà ce wrapper ; les invocations standalone ne l'avaient pas.

#### Nettoyage

- **Paquet `dictee-debug` orphelin sur Arch** — `options=('!debug')` dans les PKGBUILDs empêche le sibling vide.
- **Warning `restart_daemons` dead-code** durant `cargo build` — cfg de la fonction aligné avec celui de l'appelant.

### Notes pour les upgraders

- **Widget plasmoïde sur KDE** : l'instance widget en cours garde l'ancien QML en mémoire après un upgrade de paquet. Lance `kquitapp6 plasmashell && kstart plasmashell` (ou logout / login) pour que le fix indicateur LT prenne effet sur les widgets déjà épinglés.
- **Groupes runtime** : toute session ouverte *avant* l'install garde ses anciens groupes supplémentaires jusqu'au prochain login. dictee gère ça en interne (sg wrappers), mais le changement n'apparaîtra dans `groups` qu'au prochain logout/login.

---

## v1.3.2

Sortie **2026-05-05**. Release de correction qui adresse 8 bugs visibles côté utilisateur accumulés depuis v1.3.1, tous remontés pendant une session unique de tests sur VMs Fedora et Ubuntu.

🔗 [Page de release](https://github.com/rcspam/dictee/releases/tag/v1.3.2) · 9 assets (même format que v1.3.1).

### Ce qui est corrigé

#### Réinstallation / installation
- **`uninstall.sh`** prompte avant de supprimer les configs personnelles (nouveau flag `--keep-configs` pour la symétrie avec `--keep-models`). Supprime aussi enfin `~/.config/dictee.conf` — le fichier passait à travers `--purge` qui ne supprimait que le répertoire `~/.config/dictee/`, laissant le `.conf` orphelin. Conséquence : à la réinstallation, le wizard était à tort skippé parce que `DICTEE_SETUP_DONE=true` survivait.
- **`install.sh`** auto-restart `dictee-ptt` à la réinstallation quand `dictee.conf` est préservé, pour que la touche PTT marche immédiatement. Robuste à `curl | sudo bash` (auto-détecte `SUDO_USER`).
- **`dictee-reset`** restart maintenant `dictee-ptt`. Le bouton « Reset » du plasmoïde / tray est enfin un vrai reset, plus juste un kick du daemon ASR.

#### Plasmoïde
- **Régression du focus du bouton Dictation corrigée** (revert de l'auto-pin introduit en v1.3.0). L'auto-pin supposait que `animation-speech-ctl` rendait l'activation à l'éditeur — vérifié dans le code source qu'il ne le fait pas (`set_accept_focus(False)` + `KeyboardMode.NONE`). Le texte tapé par `dotool` arrive de nouveau dans la fenêtre éditeur précédente.

#### Raccourci cheatsheet — refactor complet
- Les modes `Mod+<touche PTT>` sont désormais gérés directement par `dictee-ptt` (même chemin que `Alt+<touche PTT>` pour la traduction). **Plus de dépendance à `kglobalaccel` ou `gsettings`** — fonctionne identiquement sur KDE *et* GNOME.
- Le raccourci par défaut passe de `Same key + Ctrl + Alt` (qui collisionnait avec la bascule de TTY virtuels via `Ctrl+Alt+Fn` sur Linux) à `Disabled` — l'utilisateur active explicitement.
- Nouvelle option : **`Super + same key`** (remplace l'option `Ctrl+Alt+key` non sécurisée).
- La bannière first-run est maintenant i18n en 7 langues (était hardcodée en français) et affiche le vrai raccourci configuré (était hardcodé `Ctrl+Alt+H`).

#### Tray
- Le spawn de `dictee-setup` depuis le menu tray / dialog first-run est maintenant détaché du scope systemd transient (`systemd-run --user --scope --collect`) pour qu'il survive au `sys.exit()` du tray sur GNOME (`app-gnome-*.scope` avec `KillMode=control-group` tuait le child immédiatement).

#### Packaging
- **Le postinst CUDA skippe le téléchargement pip de ~1,5 Go sur les machines sans GPU NVIDIA**. Le paquet `dictee-cuda` détecte la présence d'un GPU NVIDIA (`/proc/driver/nvidia/` ou `/dev/nvidia0`). Sinon, il imprime une note courte et le fallback runtime (introduit en v1.3.1) prend le relais. Installation sur machine CPU-only désormais quasi-instantanée.
- **`python3-evdev` passe en dépendance dure** (`Depends:` / `Requires:`). Sur Fedora c'était un `Recommends`, installé *après* le `%post` du paquet — donc quand le post-install restartait `dictee-ptt`, evdev n'était pas dispo et le daemon retombait en mode raw `/dev/input` où la touche PTT fuyait vers les apps focusées. Avec `evdev` en dur, le service démarre en mode `evdev (grab + uinput)` directement.

### Mise à jour

```bash
# Debian / Ubuntu
sudo apt install ./dictee-{cpu,cuda}_1.3.2_amd64.deb

# Fedora / openSUSE
sudo dnf install ./dictee-{cpu,cuda}-1.3.2-1.x86_64.rpm

# Arch (AUR)
yay -S dictee   # ou dictee-cuda
```

Mise à jour in-place. Pas de migration de config.

---

## v1.3.1
*(supersédée par v1.3.2 — gardée pour l'historique)*

Sortie **2026-05-04**. Release de correction qui adresse quatre bugs visibles côté utilisateur de v1.3.0, tous rencontrés le premier jour sur des configs réelles (VM Fedora fresh, machines headless sans driver NVIDIA fonctionnel, deux transcriptions enchaînées rapidement).

🔗 [Page de release](https://github.com/rcspam/dictee/releases/tag/v1.3.1) · 9 assets (mêmes que v1.3.0).

### Ce qui est corrigé

- **Fallback automatique CUDA → CPU au runtime.** Le paquet CUDA sonde désormais `/proc/driver/nvidia/gpus/` au démarrage et bascule en CPU sans bruit sur n'importe quelle machine sans driver NVIDIA fonctionnel — VM virtio, conteneurs headless, postes où le driver a été retiré. Avant, le daemon crashait en boucle de redémarrage avec `cudaSetDevice failed: driver insufficient`. Nouvelle variable d'environnement `DICTEE_FORCE_CPU=1` pour forcer CPU même quand un GPU est présent.
- **`uinput` chargé automatiquement sur Fedora / RHEL / openSUSE.** Ajout de `/etc/modules-load.d/dictee-uinput.conf` et `modprobe uinput` dans le post-install pour que `dictee-ptt` et `dotool` puissent ouvrir `/dev/uinput`. Sans cela, le raccourci F8 push-to-talk était mort sur une Fedora fraîchement installée — le module kernel n'est pas auto-chargé par défaut comme sur Arch / Ubuntu.
- **Le check « Service ASR » de l'assistant de configuration est maintenant strict.** La dernière page du wizard interroge `systemctl is-active` pendant jusqu'à 6 s **et** vérifie que la socket Unix du daemon existe ; elle ne peut plus annoncer « Tout est prêt ! » alors que le service est bloqué en `activating (auto-restart)`.
- **L'onglet d'analyse LLM hérite du bon compteur `#N`.** Si vous cliquez *Analyse LLM* depuis un onglet diarisé après avoir lancé une seconde transcription simple, l'onglet de résultat affiche maintenant `#1 LLM: Synthèse` (correspondant à la source), plus `#2`.
- **Le bouton Transcribe + le toggle diarize + l'auto-traduction restent désactivés pendant tout le run**, y compris la brève transition phase 1 → phase 2 de la diarisation deux phases, donc impossible de lancer un second job en plein milieu.

### Mise à jour

```bash
# Debian / Ubuntu
sudo apt install ./dictee-{cpu,cuda}_1.3.1_amd64.deb

# Fedora / openSUSE
sudo dnf install ./dictee-{cpu,cuda}-1.3.1-1.x86_64.rpm

# Arch (AUR)
yay -S dictee   # ou dictee-cuda
```

Mise à jour in-place ; pas de migration de config. Si vous aviez installé v1.3.0 et touché le bug F8 mort sur Fedora, le post-install de v1.3.1 charge `uinput` immédiatement — pas besoin de redémarrer.

---

## v1.3.0

Sortie **2026-05-03**. Cumulatif depuis v1.2.0 — 629 commits, 9 mois de développement.

🔗 [Page de release](https://github.com/rcspam/dictee/releases/tag/v1.3.0) · 9 assets (CPU + CUDA `.deb` / `.rpm`, plasmoid `.deb` / `.rpm` / `.plasmoid`, `.tar.gz` universel, tarball source).

Points forts (notes complètes sur la page de release) :
- **Canary-1B v2** comme backend ASR (NVIDIA AED, 7 langues, 12 paires de traduction natives ↔ EN)
- **Pipeline chunked** pour la diarisation de fichiers longs (plus de cap 10-15 min sur 8 GB VRAM)
- Pipeline **analyse LLM** sur transcriptions diarisées : 6 profils built-in × 14 presets de provider (Ollama / OpenAI / Claude / Gemini / Mistral / DeepSeek / Perplexity / Groq / Cerebras / OpenRouter / etc.)
- **`dictee-transcribe`** — nouvelle fenêtre dédiée à la transcription de fichiers (lecteur audio synchronisé avec timeline, exports multi-tab, LLM/Translate per-tab)
- **5 backends de traduction** (Canary, LibreTranslate, Ollama, Google, Bing) + refonte du pad Translate per-file
- **6 langues i18n** complètes (FR / DE / ES / IT / PT / UK)
- **Libs CUDA portables** via pip venv au postinst (pas de dépôt NVIDIA système requis)

### Historique des pré-releases

Le cycle v1.3 est passé par 5 betas + 3 release candidates entre 2026-04-15 et 2026-05-02. Chacune reste préservée sur GitHub pour la traçabilité :

- [v1.3.0-rc3](https://github.com/rcspam/dictee/releases/tag/v1.3.0-rc3) (2026-05-02) — analyse LLM sur diarisation + pipeline chunked + UI polish
- [v1.3.0-rc2](https://github.com/rcspam/dictee/releases/tag/v1.3.0-rc2)
- [v1.3.0-rc1](https://github.com/rcspam/dictee/releases/tag/v1.3.0-rc1) (2026-04-20)
- v1.3.0-beta1 → beta5 (2026-04-15 → 2026-04-19)

#### v1.3.0-rc1 — notes d'origine

Sortie **2026-04-20**. Premier release candidate. Contient 3 fixes de dernière minute trouvés pendant le round de test VM.

🔗 [Page de release](https://github.com/rcspam/dictee/releases/tag/v1.3.0-rc1) · 8 assets (CPU + CUDA `.deb`/`.rpm` + plasmoid + tarballs).

Sortie **2026-04-20**. Premier release candidate. Contient 3 fixes de dernière minute trouvés pendant le round de test VM.

🔗 [Page de release](https://github.com/rcspam/dictee/releases/tag/v1.3.0-rc1) · 8 assets (CPU + CUDA `.deb`/`.rpm` + plasmoid + tarballs).

**Fixes par-dessus beta5 :**
- `72ec24f` — **Bannière theme-aware** sur session KDE Fedora fraîche (`kreadconfig6 ColorScheme` retourne vide → fallback sur palette Qt)
- `44649bb` — **Sync traduction du wizard** + **130 langues cibles** dans le dropdown + largeurs de combos alignées
- `130ab95` — **Popup plasmoid** : combo langue compacte, popup dropdown assez large pour les codes 5 caractères (`pt-BR`, `zh-CN`), popup se ferme à la désactivation de la fenêtre

### v1.3.0-beta5

Sortie **2026-04-19**. Candidate pré-RC.

**Fonctionnalités (beta3 → beta5) :**
- `f9cff13` — **Toggles cross-process du plasmoid** : interrupteurs LLM / Short / Meeting synchronisés entre tray, plasmoid et `dictee.conf`
- `d11c9b3` — Binaire **batch diarize** compilé + **warning fichiers longs** dans `dictee-transcribe` quand `>10 min + diarisation + CUDA`
- `b179143` — **Formatage heures françaises** (`"14 h 30"`) + **signes égal entourés** (`"deux égale deux"` → `"2 = 2"`)
- `3ccadf4`, `50366af` — Fixes UI onglet Rules (largeurs combos, scrollbar, split ligne "Ajouter une règle")

**Améliorations build CUDA :**
- `bbca0f9` — **Intégrer les libs CUDA via venv pip** au lieu des paquets OS — plus de dépendance système-wide `cuda-cudart-12`
- `d60ba9f` — Intégrer `libonnxruntime_providers_cuda.so` dans le paquet

### v1.3.0-betas

Série de betas précédente (**beta1 → beta4**, 2026-04-15 → 2026-04-17) :

**Exceptions short-text keepcaps** (7 langues) :
- Nouveau dialogue pour préservation d'acronymes par langue (SDK, API, GPT-4…)
- Toggle mode correspondance étendu (au-delà de short_text)
- ~50 exceptions par défaut par langue

**Sûr multi-utilisateur :**
- Suffixe UID sur fichiers d'état `/dev/shm` → plus de conflits cross-user
- `keepcaps.conf` maintenant dans `~/.config/dictee/` (spécifique utilisateur)

**Améliorations LibreTranslate :**
- Bouton purge modèles inutilisés dans setup
- Taille volume rafraîchie de façon asynchrone
- Gestion conteneur Docker depuis le wizard

**Post-traitement :**
- Préservation espaces continuation + traduction
- Dictée numéros de version (`"un point trois point zéro"` → `"1.3.0"`)
- Virgules décimales pour le français (`"un virgule cinq"` → `"1,5"`)

**Couverture de tests :**
- 682 tests de post-traitement (était ~400 en v1.2)
- 148 tests de pipeline (nouveau)
- Job CI avec `XDG_CONFIG_HOME` isolé

**Packaging :**
- 8 → **10 assets de release** (ajout variantes RPM pour Fedora/openSUSE)
- PKGBUILD Arch mis à jour pour v1.3
- Installeur supporte `/releases?per_page=1` pour récupérer les prereleases

---

## v1.2.0

Sortie **2025-12**. Refonte majeure des backends.

**Fonctionnalités :**
- **4 backends ASR** unifiés (Parakeet, Canary, Whisper, Vosk)
- **Canary-1B v2** avec traduction intégrée (25 langues européennes ↔ EN, 48 paires)
- **Pipeline post-traitement** formalisé en 12 étapes
- **Changement backend rapide** via `dictee-switch-backend`
- **Assistant premier lancement** (était optionnel avant)
- **Outil CLI `dictee-test-rules`**
- **UI sidebar** avec diagrammes pipeline dual

**Changements breaking :**
- Dépendance Python `onnx-asr` **retirée** — Canary tourne maintenant via wrapper ONNX Rust natif (même code path que Parakeet)
- Ancien format `dictee.conf` migré automatiquement au premier lancement

---

## v1.1.0

Sortie **2025-09**. Ajout des backends de traduction.

**Fonctionnalités :**
- Intégration LibreTranslate
- Intégration Ollama
- Google + Bing via `translate-shell`
- Sélecteur langue cible dans plasmoid
- Variable d'environnement `DICTEE_LANG_TARGET`

---

## v1.0.0

Sortie **2025-05**. Première release publique.

**Fonctionnalités :**
- ASR Parakeet-TDT 0.6B v3
- Plasmoid KDE Plasma 6
- Icône tray PyQt6
- Assistant de configuration
- Post-traitement basique (règles, dictionnaire)
- Raccourcis clavier (KDE + GNOME)
- Packaging `.deb` seulement

---

## Roadmap v1.4+

Périmètre provisoire pour v1.4 (ordonné par ratio valeur/complexité) :

- **Whisper translate** — traduction multi-cible via `task="translate"` (EN seul, alternative offline à la limite 4 paires de langues de Canary)
- **Hotword boosting** — biaiser le décodage ASR vers des noms / termes personnalisés sans ré-entraîner (shallow fusion sur logits TDT, Parakeet seul)
- **Backend Moonshine** CPU — ASR ultra-rapide anglais-only pour setups faible consommation
- **CLI speech-to-text** — piper de l'audio, récupérer du texte (usage headless, dictée serveur)
- **VAD (Voice Activity Detection)** — dictée mains libres sans push-to-talk
- **Transcription streaming** avec affichage texte en direct — fusionner mode streaming Vosk avec champ texte direct plasmoid
- **Overlay intégré** — remplacer `animation-speech` externe par overlay plein écran in-process
- **Packaging AppImage / Flatpak** — install portable sans paquets système
- **Applet COSMIC** + **extension GNOME Shell** — parité fonctionnelle avec plasmoid KDE sur autres bureaux
- **Mode passthrough** (visioconférences) — pw-loopback mix micro + audio app → diarisation de la réunion
- **Seuil de silence par source** — seuil RMS adaptatif selon le type de source (micro / monitor / app)

Suivi dans la mémoire projet et dans GitHub Projects. Contributions bienvenues sur n'importe lequel.

---

## Étapes suivantes

- [Page de release](https://github.com/rcspam/dictee/releases) — télécharger les dernières artefacts
- [FAQ](fr-FAQ) — pourquoi ces décisions de design ?
- [Developer-Guide#contribuer](fr-Developer-Guide#contribuer) — comment contribuer
