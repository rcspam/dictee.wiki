🌐 Langue : [English](Changelog) | **Français**

# Changelog

Cette page est un miroir des [notes de release GitHub](https://github.com/rcspam/dictee/releases) avec du contexte additionnel et des cross-links vers le wiki pour les fonctionnalités introduites dans chaque version.

Pour les artefacts de release bruts (`.deb`, `.rpm`, `.plasmoid`, tarballs), utilisez toujours la [page Releases](https://github.com/rcspam/dictee/releases). Pour les versions à venir, voir la section [Roadmap v1.4+](#roadmap-v14) au fond.

## Table des matières
- [v1.3.0 (actuelle)](#v130-actuelle)
  - [v1.3.0-rc1 (2026-04-20)](#v130-rc1)
  - [v1.3.0-beta5 (2026-04-19)](#v130-beta5)
  - [v1.3.0-beta1 → beta4](#v130-betas)
- [v1.2.0](#v120)
- [v1.1.0](#v110)
- [v1.0.0](#v100)
- [Roadmap v1.3 finale](#roadmap-v13-finale)
- [Roadmap v1.4+](#roadmap-v14)

---

## v1.3.0 (actuelle)

Release majeure focalisée sur le **polish UX**, la **sûreté multi-utilisateur**, le **raffinement post-traitement** et le **pipeline diarisation**. Total : 30+ commits sur ~6 semaines.

### v1.3.0-rc1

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

## Roadmap v1.3 finale

Cible : 2026-05. Devrait atterrir avant qu'une v1.3.0 stable soit taguée.

- **Pipeline auto-chunking** pour fichiers longs + diarisation
  - Binaire `transcribe-diarize-batch` compilé en RC1, pas encore wired dans l'UI
  - Prototype validé : keynote de 54 min en 122 s, 94 % précision labeling locuteurs
- **Tests unitaires pour `_is_dark_theme()`** — extraire `dictee_theme_detect.py` avec logique isolée, ajouter 4+ tests mock (KDE-dark, KDE-light, KDE-empty-ColorScheme, GNOME-*, headless)
- **Auto-restart `dictee-setup` après install** — `pkill -HUP dictee-setup` dans postinst, ou intra-app "Mise à jour disponible, redémarrer" détecté via `mtime(/usr/bin/dictee-setup) > start_time`
- **Tests de régression onglet Rules** — re-vérifier que les fixes `50366af` + `49b7540` sont visuellement corrects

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
