🌐 Langue : [English](Configuration) | **Français**

# Configuration

Cette page est la **référence de l'interface `dictee-setup`**. Chaque onglet et sous-section est documenté ci-dessous avec un screenshot et une description courte. Pour les détails conceptuels derrière chaque fonctionnalité, suivez les liens vers les pages dédiées — cette page est un tour d'horizon rapide de la fenêtre de configuration.

`dictee-setup` est l'unique endroit où chaque option est réglable ; il écrit ses décisions dans `~/.config/dictee/dictee.conf`. L'**[assistant de configuration](fr-Setup-Wizard)** est le même binaire en mode premier lancement ; cette page couvre le mode sidebar classique que vous obtenez une fois le premier setup terminé.

> **Nouveau en v1.3.0** — une page dédiée **LLM Diarization** dans la sidebar permet de gérer les providers LLM et les profils d'analyse (synthèse / chapitrage / correction ASR sur transcriptions diarisées). Tour complet sur la page [fr-LLM-Diarization](fr-LLM-Diarization).

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-welcome.png" alt="Écran d'accueil de dictee-setup" width="900">
</p>

## Table des matières
- [Lancer dictee-setup](#lancer-dictee-setup)
- [Backend ASR](#backend-asr)
  - [Parakeet-TDT](#parakeet-tdt) · [faster-whisper](#faster-whisper) · [Vosk](#vosk) · [Canary](#canary) · [Nemotron](#nemotron)
- [Traduction](#traduction)
  - [Google](#google) · [Bing](#bing) · [LibreTranslate](#libretranslate) · [Ollama](#ollama) · [Canary intégré](#canary-intégré)
- [Raccourcis clavier](#raccourcis-clavier)
- [Microphone](#microphone)
- [Retour visuel](#retour-visuel)
- [Notifications](#notifications)
- [Options](#options)
- [Post-traitement](#post-traitement)
  - [Règles regex](#règles-regex)
  - [Continuation](#continuation)
  - [Règles par langue](#règles-par-langue)
  - [Dictionnaire](#dictionnaire)
  - [Correction LLM](#correction-llm)
  - [Panneau de test](#panneau-de-test)
- [À propos](#à-propos)
- [Où se trouve le fichier de configuration ?](#où-se-trouve-le-fichier-de-configuration-)

---

## Lancer dictee-setup

Quatre points d'entrée, tous ouvrent le même binaire :

| Méthode | Commande / Action |
|---|---|
| **Terminal** | `dictee-setup` (sidebar classique) — `dictee-setup --wizard` (force l'assistant de première exécution) |
| **Menu d'applications** | Chercher **« Configuration de Dictée »** (Paramètres · Accessibilité) |
| **Icône tray** | Clic droit sur l'icône dictée → **Configurer Dictée** |
| **Widget plasmoid** | Clic droit sur le plasmoid dictée → **Configurer** (KDE Plasma 6) |

La première fois que vous lancez dictee-setup (sans `~/.config/dictee/dictee.conf`), l'**[assistant de configuration](fr-Setup-Wizard)** guidé s'ouvre automatiquement. Une fois terminé, la même commande ré-ouvre le mode sidebar documenté ci-dessous.

---

## Backend ASR

Choisissez le moteur de reconnaissance vocale qui transforme votre voix en texte. dictée fournit **cinq backends**, chacun affiche ses options propres (variante du modèle, langue, hotwords, VAD, beam size, compute type) dans l'onglet ASR.

### Parakeet-TDT

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-parakeet.png" alt="Backend ASR — configuration Parakeet-TDT" width="900">
</p>

Choix par défaut recommandé — 25 langues, ponctuation + capitalisation natives, meilleure précision sur GPU. Consommation VRAM raisonnable grâce au décodeur TDT (prédiction de durée factorisée). Couvre la plupart des langues européennes + asiatiques.

👉 Détails : [Parakeet-TDT-Deep-Dive](fr-Parakeet-TDT-Deep-Dive).

### faster-whisper

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-whisper.png" alt="Backend ASR — configuration faster-whisper" width="900">
</p>

Fait tourner les modèles OpenAI Whisper (tiny → large-v3) en local via ctranslate2. Expose VAD, beam size, hotwords, initial prompt, et compute type (int8 / float16). Parfait pour les langues hors de la couverture Parakeet.

### Vosk

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-vosk.png" alt="Backend ASR — configuration Vosk" width="900">
</p>

Backend léger, CPU-friendly, avec modèles par langue. Précision inférieure à Parakeet / Whisper mais tourne sur des appareils peu puissants (Raspberry Pi, SBC ARM, vieux portables).

### Canary

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-canary.png" alt="Backend ASR — configuration Canary 1B v2" width="900">
</p>

Même moteur Rust que Parakeet, avec une fonction en plus : **traduction intégrée** (48 paires de langues directement depuis l'ASR, sans backend de traduction séparé). Sélectionnez la langue cible dans l'onglet traduction — le modèle Canary fait la passe ASR et la passe traduction en une seule.

### Nemotron

Backend streaming, anglais uniquement. Meilleur choix pour des sous-titres temps-réel quand vous privilégiez la latence faible à la couverture multilingue. Utilise un binaire daemon séparé.

👉 Comparatif complet + quand choisir lequel : [ASR-Backends](fr-ASR-Backends) · réglages GPU : [GPU-Setup](fr-GPU-Setup).

## Traduction

La traduction est **optionnelle** et **désactivée par défaut**. Quand elle est activée, dictée transcrit d'abord avec votre backend ASR, puis traduit le résultat avant de coller. Cinq backends : deux cloud, trois auto-hébergés.

### Google

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-google.png" alt="Traduction — backend Google" width="900">
</p>

Choix par défaut. Utilise `translate-shell` en arrière-plan, 100+ langues, pas de clé API requise. Nécessite une connexion internet et envoie chaque énoncé à Google.

### Bing

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-bing.png" alt="Traduction — backend Bing" width="900">
</p>

Également via `translate-shell`, couverture linguistique similaire à Google. À utiliser en fallback, ou si vous préférez les formulations Bing aux formulations Google.

### LibreTranslate

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-libretranslate.png" alt="Traduction — LibreTranslate (Docker)" width="900">
</p>

**Auto-hébergé**, Docker-based, entièrement hors-ligne. Choisissez les packs de langues voulus — dictée lance le `docker run` correspondant pour vous et l'UI expose les boutons purge / stop / start pour gérer le cycle de vie.

### Ollama

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-ollama-no-model.png" alt="Modèle Ollama pas encore récupéré" width="900">
  <br>
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-ollama-model-downloading.png" alt="Modèle Ollama en téléchargement" width="900">
  <br>
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-ollama-ok.png" alt="Modèle Ollama prêt" width="900">
</p>

**LLM auto-hébergé** (translategemma, aya, etc.) via Ollama. Les trois états ci-dessus — modèle absent, en téléchargement, prêt — sont tous gérés inline : le bouton **Download** récupère le modèle sélectionné sans sortir de la fenêtre.

### Canary intégré

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-canary-translate.png" alt="Traduction — onglet Canary intégré" width="900">
</p>

Pas de backend supplémentaire : le modèle ASR Canary fait la traduction lui-même (**48 paires de langues**, 25 langues ↔ anglais) en une seule passe. Choisissez la langue source et cible dans l'onglet traduction — le panneau affiche un bandeau vert rappelant que Canary gère ça nativement, et masque le sélecteur de backend (non applicable). Pour les paires hors des 48 supportées, passez à un autre backend ASR + une traduction cloud/auto-hébergée. Voir [Canary](#canary) dans la section ASR ci-dessus.

👉 Comparatif des backends + matrice de confidentialité : [Translation](fr-Translation) · installation Ollama détaillée : [Ollama-Setup](fr-Ollama-Setup).

## Raccourcis clavier

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-shortcut.png" alt="Onglet raccourcis clavier" width="900">
</p>

Assignez les raccourcis globaux qui démarrent / arrêtent la dictée, basculent en mode meeting, ouvrent le panneau de test post-traitement, annulent, etc. Cliquez sur une ligne pour capturer une nouvelle combinaison ; les valeurs par défaut sont F9 / Alt+F9 / Ctrl+F9.

👉 Catalogue complet + particularités KDE/GNOME : [Keyboard-Shortcuts](fr-Keyboard-Shortcuts).

## Microphone

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-micro.png" alt="Onglet microphone" width="900">
</p>

Choisissez le périphérique d'entrée, ajustez le seuil de détection de silence, activez l'auto-unmute (laisse dictée dé-muter le micro pendant la durée d'une dictée puis le re-mute ensuite), et configurez la pré-emphase.

## Retour visuel

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-visual-feedback.png" alt="Onglet retour visuel" width="900">
</p>

Choisissez comment dictée signale les états enregistrement / transcription / hors-ligne — icône tray, widget plasmoid, les deux, ou aucun. Plusieurs thèmes d'icônes disponibles (active, recording, transcribing…).

👉 Détails : [Tray-Icon](fr-Tray-Icon) · [Plasmoid-Widget](fr-Plasmoid-Widget).

## Notifications

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-notification.png" alt="Onglet notifications" width="900">
</p>

Basculez les notifications desktop pour succès / échec / dictée longue / résultat de traduction. Utilise la stack de notifications native de votre bureau (KDE, GNOME, etc.).

## Options

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-options.png" alt="Onglet options" width="900">
</p>

Options diverses qui ne rentrent pas dans les autres onglets : logs de debug, auto-démarrage à l'ouverture de session, canal de mise à jour, comportement du mode meeting sur silence, auto-démarrage du daemon, et autres bascules similaires.

## Post-traitement

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp.png" alt="Post-traitement — vue d'ensemble avec pipeline SVG" width="900">
</p>

Vue d'ensemble du **pipeline de post-traitement en 12 étapes** avec diagramme SVG interactif. Deux voies : **dictée normale** (bleu) et **traduction** (orange) — chaque étape peut être activée/désactivée indépendamment. Cliquez sur une étape dans le SVG pour aller directement à son sous-onglet dédié.

👉 Concept + étape par étape : [Post-Processing-Overview](fr-Post-Processing-Overview).

### Règles regex

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-regex.png" alt="Post-traitement — éditeur de règles regex" width="900">
</p>

Transformations de texte basées sur des patterns (ex. « virgule » → `,`). Éditeur live avec coloration syntaxique, bascule d'activation par ligne, ordre de priorité, et garde anti-ReDoS. Les règles vivent dans `~/.config/dictee/rules.conf`.

👉 Syntaxe des règles, défauts intégrés, stratégies de test : [Rules-and-Dictionary](fr-Rules-and-Dictionary).

### Continuation

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-continuation.png" alt="Post-traitement — continuation" width="900">
</p>

Rappelle la dernière dictée pour éviter de capitaliser le premier mot d'une nouvelle dictée quand elle continue la phrase précédente. Couvre également la normalisation des nombres et dates (`quarante-deux` → `42`).

👉 Détails : [Numbers-Dates-Continuation](fr-Numbers-Dates-Continuation).

### Règles par langue

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-lang-rules.png" alt="Post-traitement — règles spécifiques à la langue" width="900">
</p>

Overrides par langue au-dessus des règles regex génériques — typiquement des différences de ponctuation (guillemets français vs. guillemets anglais, tréma allemand, etc.).

👉 [Rules-and-Dictionary](fr-Rules-and-Dictionary) (section règles par langue).

### Dictionnaire

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-dict.png" alt="Post-traitement — dictionnaire utilisateur" width="900">
</p>

Corrections au niveau mot (ex. erreurs ASR récurrentes sur des noms propres), mapping de variantes ASR, et hotwords / biasing pour les moteurs qui le supportent.

👉 [Rules-and-Dictionary](fr-Rules-and-Dictionary) (section dictionnaire).

### Correction LLM

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-llm.png" alt="Post-traitement — correction LLM" width="900">
</p>

Polissage LLM optionnel appliqué en position **first**, **last**, ou **hybrid** dans le pipeline. Utilise une instance Ollama locale. Bouton Download inline : récupère le modèle choisi sans sortir de l'UI.

👉 Concept + compromis : [LLM-Correction](fr-LLM-Correction) · installation Ollama : [Ollama-Setup](fr-Ollama-Setup).

### Panneau de test

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-test.png" alt="Post-traitement — panneau de test live" width="900">
</p>

Bac à sable interactif : tapez ou dictez une phrase, voyez comment chaque étape du pipeline la transforme, basculez les étapes en solo pour isoler les effets, et itérez sur vos règles sans avoir à lancer une vraie dictée.

## À propos

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-about.png" alt="Onglet à propos" width="900">
</p>

Version, licence, crédits, liens vers le dépôt et les notes de release.

## Où se trouve le fichier de configuration ?

Chaque décision prise dans `dictee-setup` atterrit dans un unique fichier plat KEY=valeur :

```
~/.config/dictee/dictee.conf
```

Le fichier est sûr à éditer à la main une fois familier avec les clés (`dictee-setup` préserve les clés inconnues à l'enregistrement). Certaines options dépendent en plus de fichiers annexes :

| Fonctionnalité | Fichier |
|---|---|
| Règles regex | `~/.config/dictee/rules.conf` |
| Dictionnaire utilisateur | `~/.local/share/dictee/user.dict` |
| Hotwords (par backend) | `~/.config/dictee/hotwords.<backend>` |
| Prompt LLM personnalisé | `~/.config/dictee/llm-custom.prompt` |

Pour **réinitialiser** toute la configuration, supprimez `dictee.conf` et relancez `dictee-setup` — l'assistant de première exécution redémarre.

---

## Étapes suivantes

- Parcours guidé de la première exécution : [Setup-Wizard](fr-Setup-Wizard).
- Choisir un moteur ASR : [ASR-Backends](fr-ASR-Backends).
- Quelque chose ne marche pas ? [Troubleshooting](fr-Troubleshooting) · [FAQ](fr-FAQ).
