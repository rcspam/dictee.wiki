🌐 Langue : [English](LLM-Diarization) | **Français**

# Analyse LLM de la diarisation

Après une [diarisation](fr-Diarization), dictée peut lancer un **LLM configurable** (Ollama local, API compatible OpenAI ou Anthropic) sur la transcription diarisée pour produire une **synthèse**, un **sommaire chapitré**, des **corrections d'erreurs ASR**, ou n'importe quel format que tu définis toi-même.

Chaque résultat apparaît dans un **nouvel onglet** à côté de la transcription brute — l'original n'est jamais modifié.

> La sortie est toujours dans **ta langue native** (`DICTEE_LANG_SOURCE` de `dictee.conf`), même si l'enregistrement est dans une autre langue.

## Ouvrir la page LLM Diarization

Dans `dictee-setup`, sidebar → **LLM Diarization** :

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diarization.png" alt="Page LLM Diarization dans dictee-setup" width="880">
</p>

Deux boutons : **Manage providers…** et **Manage profiles…**. Configure les providers d'abord, puis les profils.

## Gérer les providers

Les providers sont les endpoints LLM (Ollama, OpenAI, Groq, Anthropic, …). dictée fournit des built-ins ; tu peux aussi ajouter les tiens.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diar-manage.png" alt="Dialog Manage providers" width="720">
</p>

### Ajouter un provider

Clique sur **Add…** pour ouvrir l'éditeur. Choisis un **Preset** (Ollama local/cloud, LM Studio, Jan, vLLM, OpenAI, Groq, Google Gemini, Anthropic) — type, URL et schéma d'auth sont remplis automatiquement.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diar-addProvider.png" alt="Dialog d'ajout de provider avec presets" width="720">
</p>

Le champ **API key** est toujours éditable. **Test** dans la liste pingue le serveur et affiche la liste des modèles disponibles — pratique pour confirmer le nom exact.

### Éditer / supprimer

Sélectionne un provider et clique sur **Edit…** ou **Delete**. Les built-ins peuvent aussi être édités (URL, clé, override modèle) — leur nom et type restent figés, ce qui garantit qu'une réinstallation restaure la version canonique.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diar-manage-edit-providers.png" alt="Dialog d'édition de provider" width="720">
</p>

N'oublie pas **Save & Close** — Cancel jette les modifications.

## Gérer les profils

Un profil bundle un **prompt** + **mode** + **provider/modèle par défaut**. Trois sont fournis :

| Profil | Mode | Ce qu'il fait |
|---|---|---|
| **Synthèse** | global | Markdown : Résumé / Décisions / Actions / Questions ouvertes |
| **Chapitrage** | global | Liste `[HH:MM:SS] Titre`, ~1 toutes les 2-5 min |
| **Correction ASR** | per-segment | Transcription diarisée nettoyée (un appel LLM par tour de parole) |

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-llm-diar-manage-edit-profiles.png" alt="Dialog d'édition de profil" width="780">
</p>

La liste des modèles est **auto-peuplée** à l'ouverture du dialog (plus besoin de cliquer Refresh). Les profils built-in sont en lecture seule ; clique sur **Duplicate** pour partir d'un built-in.

## Lancer une analyse

Une fois providers et profils configurés, ouvre **`dictee-transcribe`**, charge un audio, lance une diarisation, puis clique sur **LLM analysis…** à côté des boutons Export.

1. Choisis un **Profil** — le dialog auto-sélectionne son Provider + Modèle préférés.
2. Modifie Provider ou Modèle si tu veux ; le bouton **🔄 Refresh** retire la liste des modèles avec retour explicite.
3. Clique sur **Generate**. Un nouvel onglet `LLM: <profil>` apparaît tout de suite avec un spinner braille (`⠋⠙⠹⠸…`) ; il s'arrête quand le résultat tombe.
4. Tu peux lancer **plusieurs analyses** sur la même transcription — chacune dans son onglet.

> Si tu as renommé `Speaker 1 → Alice` dans l'accordéon de renommage, le LLM reçoit `[Alice]` à la place — pratique pour les prompts du type « qui a dit quoi ».

## Exporter le résultat

Sur n'importe quel onglet LLM, clique sur **Export…** pour sauver en **Markdown** (`.md`) ou **PDF** avec nom de fichier et dossier éditables. Le PDF est rendu via `QTextDocument.setMarkdown()` + `QPrinter` — même rendu que l'onglet à l'écran.

## Conseils & limites

- **La langue de sortie** est forcée sur `DICTEE_LANG_SOURCE` (ta langue native). Si tu transcris du contenu anglais mais veux une synthèse française, ça marche tel quel.
- **LLM local (Ollama Gemma 3 4B)** consomme ~3 GB VRAM. Sur une GPU 8 GB, lance **la diarisation d'abord, puis le LLM** — Parakeet libère sa VRAM avant l'appel LLM.
- **Endpoints derrière Groq / Cloudflare** : dictée envoie `User-Agent: dictee/1.3 …` pour éviter les 403.

## Et après

- [fr-dev-LLM-Diarization](fr-dev-LLM-Diarization) — internals : chemins de stockage, schéma JSON, variables de prompt, CLI, dépannage complet.
