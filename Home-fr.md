🌐 Langue : [English](Home) | **Français**

# dictée — Wiki

**Dictée vocale Linux** avec reconnaissance vocale locale, traduction optionnelle, et intégration complète KDE Plasma 6 / GNOME. Supporte 4 backends ASR (Parakeet-TDT, Canary, faster-whisper, Vosk) dans 25+ langues.

Ce wiki est le compagnon technique du [README](https://github.com/rcspam/dictee/blob/master/README.fr.md). Le README explique ce qu'est dictée, comment l'installer et l'usage typique. Le wiki approfondit la configuration, les internes des backends, le pipeline de post-traitement, le dépannage et la contribution.

## 🚀 Trois parcours d'entrée

**Je veux l'installer** → [Installation](Installation-fr) · [GPU-Setup](GPU-Setup-fr)

**Je veux comprendre son fonctionnement** → [ASR-Backends](ASR-Backends-fr) · [Post-Processing-Overview](Post-Processing-Overview-fr) · [Translation](Translation-fr)

**Je veux contribuer ou compiler depuis les sources** → [Developer-Guide](Developer-Guide-fr) · [Building from source](Developer-Guide-fr#compiler-depuis-les-sources) · [Testing](Developer-Guide-fr#tests)

## 📖 Index complet des pages

### Premiers pas
- [Installation](Installation-fr) — une ligne, `.deb`/`.rpm`/AUR/tarball, aarch64/Jetson, distros non packagées
- [GPU-Setup](GPU-Setup-fr) — prérequis CUDA par distribution, cuDNN, détection GPU, fallback CPU

### Reconnaissance vocale (ASR)
- [ASR-Backends](ASR-Backends-fr) — table comparative, quand choisir chaque backend
- [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive-fr) — modèle principal, 25 langues, limites VRAM, plafond 10–15 min

### Traduction
- [Translation](Translation-fr) — 5 backends comparés (Canary intégré, LibreTranslate, Ollama, Google, Bing)
- [Ollama-Setup](Ollama-Setup-fr) — installation, modèles recommandés (Gemma 3 4B), prompts structurés

### Interfaces utilisateur
- [Plasmoid-Widget](Plasmoid-Widget-fr) — widget KDE Plasma 6, 5 styles d'animation, réglages avancés
- [Tray-Icon](Tray-Icon-fr) — icône systray, thèmes clair/sombre, GNOME/Ubuntu (AppIndicator)
- [Keyboard-Shortcuts](Keyboard-Shortcuts-fr) — capture KDE/GNOME, WM en mosaïque (Sway/i3/Hyprland)

### Pipeline de post-traitement
- [Post-Processing-Overview](Post-Processing-Overview-fr) — pipeline complet, ordre des étapes, diagramme
- [Rules-and-Dictionary](Rules-and-Dictionary-fr) — règles regex, dictionnaire, variantes ASR, 7 langues
- [LLM-Correction](LLM-Correction-fr) — position Ollama (first/last/hybrid), prompts
- [Numbers-Dates-Continuation](Numbers-Dates-Continuation-fr) — cardinaux/ordinaux/versions/décimales/heures + tampon de continuation

### Diarisation & CLI
- [Diarization](Diarization-fr) — Sortformer, jusqu'à 4 locuteurs, limites VRAM, batch chunked (v1.3 finale)
- [CLI-Reference](CLI-Reference-fr) — toutes les commandes : `dictee`, `dictee-switch-backend`, binaires Rust

### Référence
- [Troubleshooting](Troubleshooting-fr) — erreurs communes, OOM GPU, logs, socket daemon
- [FAQ](FAQ-fr) — pourquoi Rust ? pourquoi pas Whisper streaming ? multi-utilisateur ?
- [Developer-Guide](Developer-Guide-fr) — build, architecture, tests, workflow de contribution
- [Changelog](Changelog-fr) — historique des versions (miroir des notes de release GitHub)

## 🔗 Liens externes

- **Dépôt** : https://github.com/rcspam/dictee
- **Dernière version** : https://github.com/rcspam/dictee/releases/latest
- **Issues** : https://github.com/rcspam/dictee/issues
- **Discussions** : https://github.com/rcspam/dictee/discussions
