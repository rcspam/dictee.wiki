🌐 Langue : [English](Home) | **Français**

# dictée — Wiki

**Dictée vocale Linux** avec reconnaissance vocale locale, traduction optionnelle, et intégration complète KDE Plasma 6 / GNOME. Supporte 4 backends ASR (Parakeet-TDT, Canary, faster-whisper, Vosk) dans 25+ langues.

Ce wiki est le compagnon technique du [README](https://github.com/rcspam/dictee/blob/master/README.fr.md). Le README explique ce qu'est dictée, comment l'installer et l'usage typique. Le wiki approfondit la configuration, les internes des backends, le pipeline de post-traitement, le dépannage et la contribution.

## 🚀 Trois parcours d'entrée

**Je veux l'installer** → [Installation](fr-Installation) · [Setup-Wizard](fr-Setup-Wizard) · [GPU-Setup](fr-GPU-Setup)

**Je veux comprendre son fonctionnement** → [How-It-Works](fr-How-It-Works) (vue d'ensemble, accessible aux non-développeurs) · [ASR-Backends](fr-ASR-Backends) · [Post-Processing-Overview](fr-Post-Processing-Overview) · [Translation](fr-Translation) · [Configuration](fr-Configuration)

**Je veux contribuer ou compiler depuis les sources** → [Developer-Guide](fr-Developer-Guide) · [Building from source](fr-Developer-Guide#compiler-depuis-les-sources) · [Testing](fr-Developer-Guide#tests)

## 📖 Index complet des pages

### Premiers pas
- [Installation](fr-Installation) — une ligne, `.deb`/`.rpm`/AUR/tarball, aarch64/Jetson, distros non packagées
- [Setup-Wizard](fr-Setup-Wizard) — assistant guidé en 8 étapes au premier lancement, GIF complet du parcours
- [Configuration](fr-Configuration) — référence onglet par onglet de l'interface dictee-setup (tous les backends, PP, options UI)
- [Plasmoid-Widget](fr-Plasmoid-Widget) — widget KDE Plasma 6, 5 styles d'animation, réglages avancés
- [Tray-Icon](fr-Tray-Icon) — icône systray, thèmes clair/sombre, GNOME/Ubuntu (AppIndicator)
- [Keyboard-Shortcuts](fr-Keyboard-Shortcuts) — capture KDE/GNOME, WM en mosaïque (Sway/i3/Hyprland)
- [Voice-Commands](fr-Voice-Commands) — toutes les commandes vocales par langue + l'aide-mémoire flottant (Ctrl+Alt+F9)
- [GPU-Setup](fr-GPU-Setup) — prérequis CUDA par distribution, cuDNN, détection GPU, fallback CPU

### Reconnaissance vocale (ASR)
- [ASR-Backends](fr-ASR-Backends) — table comparative, quand choisir chaque backend
- [Parakeet-TDT-Deep-Dive](fr-Parakeet-TDT-Deep-Dive) — modèle principal, 25 langues, plafond ~5:20 min en ligne de commande (contourné par `dictee-transcribe` depuis v1.3.4)
- [Canary-1B-Deep-Dive](fr-Canary-1B-Deep-Dive) — encoder-decoder avec traduction intégrée, 7 langues, meilleure précision

### Traduction
- [Translation](fr-Translation) — 5 backends comparés (Canary intégré, LibreTranslate, Ollama, Google, Bing)
- [Ollama-Setup](fr-Ollama-Setup) — installation, modèles recommandés (Gemma 3 4B), prompts structurés

### Pipeline de post-traitement
- [Post-Processing-Overview](fr-Post-Processing-Overview) — pipeline complet, ordre des étapes, diagramme
- [Rules-and-Dictionary](fr-Rules-and-Dictionary) — règles regex, dictionnaire, variantes ASR, 7 langues
- [LLM-Correction](fr-LLM-Correction) — position Ollama (first/last/hybrid), prompts
- [Numbers-Dates-Continuation](fr-Numbers-Dates-Continuation) — cardinaux/ordinaux/versions/décimales/heures + tampon de continuation

### Diarisation & CLI
- [Diarization](fr-Diarization) — plus de limite de nombre de locuteurs sur fichiers depuis la v1.4 (réunions en direct : jusqu'à 4), pipeline chunked universel (plus de plafond VRAM sur les fichiers longs depuis v1.3.4)
- [CLI-Reference](fr-CLI-Reference) — toutes les commandes : `dictee`, `dictee-switch-backend`, binaires Rust

### Référence
- [Troubleshooting](fr-Troubleshooting) — erreurs communes, OOM GPU, logs, socket daemon
- [FAQ](fr-FAQ) — pourquoi Rust ? pourquoi pas Whisper streaming ? multi-utilisateur ?
- [Developer-Guide](fr-Developer-Guide) — build, architecture, tests, workflow de contribution
- [Changelog](fr-Changelog) — historique des versions (miroir des notes de release GitHub)

## 🔗 Liens externes

- **Dépôt** : https://github.com/rcspam/dictee
- **Dernière version** : https://github.com/rcspam/dictee/releases/latest
- **Issues** : https://github.com/rcspam/dictee/issues
- **Discussions** : https://github.com/rcspam/dictee/discussions
