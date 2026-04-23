🌐 Langue : [English](Setup-Wizard) | **Français**

# Assistant de configuration

L'**assistant de configuration** (setup wizard) est le flux guidé de première exécution qui passe en revue toutes les décisions dont dictée a besoin avant de pouvoir transcrire. Il couvre huit sujets dans l'ordre — backend ASR, raccourcis, traduction, installation Docker / Ollama éventuelle, microphone, visualisation, et un test final — puis écrit vos réponses dans `~/.config/dictee/dictee.conf`.

Sur une installation propre, l'assistant s'ouvre automatiquement au premier lancement de `dictee-setup`. Vous pouvez le rejouer à tout moment avec `dictee-setup --wizard`, ou ouvrir la fenêtre de paramètres classique (même binaire, sans l'option) pour modifier un seul réglage sans rejouer tout l'assistant.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3.gif" alt="Parcours complet de l'assistant avec sous-titres étape par étape" width="900">
</p>

## Table des matières
- [Quand l'assistant apparaît-il ?](#quand-lassistant-apparaît-il-)
- [Parcours étape par étape](#parcours-étape-par-étape)
  - [1. Choix du backend ASR](#1-choix-du-backend-asr)
  - [2. Configuration du backend ASR](#2-configuration-du-backend-asr)
  - [3. Raccourcis clavier](#3-raccourcis-clavier)
  - [4. Choix du backend de traduction](#4-choix-du-backend-de-traduction)
  - [5. Configuration de la traduction](#5-configuration-de-la-traduction)
  - [6. Installation image Docker / modèle Ollama (si nécessaire)](#6-installation-image-docker--modèle-ollama-si-nécessaire)
  - [7. Microphone, visualisation et options](#7-microphone-visualisation-et-options)
  - [8. Tests](#8-tests)
- [Relancer l'assistant plus tard](#relancer-lassistant-plus-tard)
- [Où sont stockées les réponses](#où-sont-stockées-les-réponses)

---

## Quand l'assistant apparaît-il ?

| Situation | Comportement |
|---|---|
| Premier lancement après installation | L'assistant s'ouvre automatiquement |
| `~/.config/dictee/dictee.conf` absent | L'assistant s'ouvre automatiquement |
| `DICTEE_SETUP_DONE=true` déjà présent | Fenêtre de paramètres classique, pas d'assistant |
| `dictee-setup --wizard` | Force le mode assistant, même après un premier setup |

Vous pouvez quitter à tout moment avec **Quitter l'assistant** — les réponses déjà données sont sauvegardées, mais `DICTEE_SETUP_DONE` reste à `false` pour que l'assistant se rouvre au prochain lancement tant qu'il n'est pas terminé.

## Parcours étape par étape

Les sous-titres incrustés dans le GIF ci-dessus correspondent 1-pour-1 avec les sections ci-dessous.

### 1. Choix du backend ASR

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3_step1_asr_choice.png" alt="Assistant — sélection du backend ASR" width="720">
</p>

Choisissez le moteur de reconnaissance vocale qui transformera votre voix en texte. dictée fournit **cinq backends** : Parakeet-TDT (recommandé par défaut), Canary, Vosk, faster-whisper et Nemotron. Chacun a un compromis différent sur couverture linguistique, latence, précision et VRAM.

👉 Comparatif complet : [ASR-Backends](fr-ASR-Backends) · choix GPU : [GPU-Setup](fr-GPU-Setup)
👉 Config directe par backend : [Parakeet-TDT](fr-Configuration#parakeet-tdt) · [faster-whisper](fr-Configuration#faster-whisper) · [Vosk](fr-Configuration#vosk) · [Canary](fr-Configuration#canary) · [Nemotron](fr-Configuration#nemotron).

### 2. Configuration du backend ASR

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3_step2_asr_config.png" alt="Assistant — configuration du backend ASR" width="720">
</p>

Une fois le backend choisi, l'assistant affiche ses options spécifiques — sélection du modèle (tiny/base/small/medium/large pour Whisper, v3/v2/multilingue pour Parakeet, etc.), langue, hotwords, et bascules propres au backend (VAD, beam size, compute type).

👉 Parakeet en détail : [Parakeet-TDT-Deep-Dive](fr-Parakeet-TDT-Deep-Dive)
👉 Config directe par backend : [Parakeet-TDT](fr-Configuration#parakeet-tdt) · [faster-whisper](fr-Configuration#faster-whisper) · [Vosk](fr-Configuration#vosk) · [Canary](fr-Configuration#canary) · [Nemotron](fr-Configuration#nemotron).

### 3. Raccourcis clavier

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3_step3_shortcuts.png" alt="Assistant — attribution des raccourcis clavier" width="720">
</p>

Assignez les raccourcis globaux qui démarrent / arrêtent la dictée, basculent en mode meeting, ouvrent le panneau de test post-traitement, etc. L'assistant pré-remplit des valeurs par défaut raisonnables (F9 / Alt+F9 / Ctrl+F9) et permet de capturer une nouvelle combinaison en cliquant sur la ligne du raccourci.

👉 Catalogue complet + particularités KDE/GNOME : [Keyboard-Shortcuts](fr-Keyboard-Shortcuts).

### 4. Choix du backend de traduction

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3_step4_translation_choice.png" alt="Assistant — sélection du backend de traduction" width="720">
</p>

La traduction est **optionnelle** et **désactivée par défaut**. Si vous voulez que dictée colle le texte traduit au lieu de l'original, choisissez parmi cinq backends : Google, Bing, LibreTranslate (Docker auto-hébergé), Ollama (LLM auto-hébergé), ou Canary (traduction ASR intégrée, pas de backend supplémentaire).

👉 Comparatif + matrice de confidentialité : [Translation](fr-Translation)
👉 Config directe par backend : [Google](fr-Configuration#google) · [Bing](fr-Configuration#bing) · [LibreTranslate](fr-Configuration#libretranslate) · [Ollama](fr-Configuration#ollama) · [Canary intégré](fr-Configuration#canary-intégré).

### 5. Configuration de la traduction

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3_step5_translation_config.png" alt="Assistant — configuration du backend de traduction" width="720">
</p>

Langues source / cible, choix du modèle (pour Ollama), URL LibreTranslate, ou paire de langues Canary. Si le backend n'est pas installé ou injoignable, l'assistant affiche un avertissement rouge et la commande CLI à exécuter pour le corriger.

👉 Configuration traduction : [Translation](fr-Translation) · Ollama : [Ollama-Setup](fr-Ollama-Setup)
👉 Config directe par backend : [Google](fr-Configuration#google) · [Bing](fr-Configuration#bing) · [LibreTranslate](fr-Configuration#libretranslate) · [Ollama](fr-Configuration#ollama) · [Canary intégré](fr-Configuration#canary-intégré).

### 6. Installation image Docker / modèle Ollama (si nécessaire)

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3_step6_docker_ollama.png" alt="Assistant — installation image Docker / modèle Ollama" width="720">
</p>

Si vous avez choisi LibreTranslate (Docker) ou Ollama, l'assistant propose de **récupérer les ressources nécessaires pour vous** :
- LibreTranslate → one-liner `docker run` avec les packs de langues demandés.
- Ollama → `ollama pull <modèle>` pour le modèle de traduction ou de correction LLM choisi.

Si le moteur lui-même n'est pas encore installé, l'assistant affiche la commande CLI d'installation (`curl -fsSL https://ollama.com/install.sh | sh` pour Ollama, commande spécifique à la distribution pour Docker) pour que vous puissiez installer dans un terminal puis revenir à l'assistant.

👉 Configuration Ollama détaillée : [Ollama-Setup](fr-Ollama-Setup) · problèmes Docker : [Troubleshooting](fr-Troubleshooting)
👉 Parcours d'installation directs : [Configuration#ollama](fr-Configuration#ollama) (3 états Ollama) · [Configuration#libretranslate](fr-Configuration#libretranslate) (image Docker).

### 7. Microphone, visualisation et options

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3_step7_microphone.png" alt="Assistant — microphone, visualisation et options" width="720">
</p>

Dernière étape de configuration : choix du périphérique d'entrée, du retour visuel (tray uniquement, widget plasmoid, ou les deux), activation de l'auto-unmute, de l'auto-démarrage, du mode meeting, et des services optionnels (daemon au démarrage, passthrough loopback).

👉 Interfaces utilisateur : [Tray-Icon](fr-Tray-Icon) · [Plasmoid-Widget](fr-Plasmoid-Widget).

### 8. Tests

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/wizard_1.3_step8_tests.png" alt="Assistant — panneau de test en direct" width="720">
</p>

L'assistant se termine par un **panneau de test en direct** : prononcez une phrase, voyez ce que dictée transcrit, vérifiez les règles de post-traitement, et confirmez le pipeline de bout en bout. Si quelque chose cloche, le bouton Précédent vous ramène à la section concernée sans perdre vos réponses.

## Relancer l'assistant plus tard

Trois façons de revenir :
- **`dictee-setup --wizard`** depuis un terminal — force le mode assistant quel que soit l'état du setup.
- **Icône tray → Paramètres → Assistant de configuration** (bouton dans la fenêtre de config principale).
- **Supprimer `~/.config/dictee/dictee.conf`** et relancer `dictee-setup` — simule une installation fraîche.

## Où sont stockées les réponses

Toutes les décisions de l'assistant atterrissent dans un unique fichier plat KEY=valeur :

```
~/.config/dictee/dictee.conf
```

Bascules traduction / ASR / LLM, modèles sélectionnés, raccourcis clavier, nom du microphone, préférences visuelles — tout. Le fichier est sûr à éditer à la main une fois familier avec les clés ; `dictee-setup` préserve les clés inconnues à l'enregistrement.

👉 Référence de configuration avancée : [CLI-Reference](fr-CLI-Reference) · règles post-traitement : [Rules-and-Dictionary](fr-Rules-and-Dictionary).

---

## Étapes suivantes

- Lisez le comparatif [ASR-Backends](fr-ASR-Backends) pour choisir le bon moteur selon votre usage.
- Configurez des [Keyboard-Shortcuts](fr-Keyboard-Shortcuts) qui n'entrent pas en conflit avec votre bureau.
- Si vous rencontrez un souci pendant l'assistant, consultez [Troubleshooting](fr-Troubleshooting).
