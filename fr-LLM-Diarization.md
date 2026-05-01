🌐 Langue : [English](LLM-Diarization) | **Français**

# Analyse LLM de la diarisation

L'**analyse LLM de la diarisation** lance un LLM configurable (Ollama local, API compatible OpenAI ou Anthropic) sur une **transcription diarisée** pour produire une synthèse, un sommaire chapitré, des corrections d'erreurs ASR, ou n'importe quel format que vous définissez vous-même. Contrairement à la [LLM-Correction](fr-LLM-Correction) (qui s'applique **par dictée** dans le pipeline en 12 étapes), cette fonctionnalité est **à la demande**, **après diarisation**, et **ne modifie jamais la transcription d'origine** — chaque résultat apparaît dans un nouvel onglet à côté du brut.

> **Pourquoi c'est séparé du reste du pipeline.** La diarisation est volontairement exclue du pipeline de post-traitement en 12 étapes (voir [Post-Processing-Overview](fr-Post-Processing-Overview)). Les labels de locuteurs (`[Speaker 1]` etc.) seraient déformés par la capitalisation, les guillemets typographiques ou les règles regex, et un prompt générique « corrige la grammaire » fusionnerait presque sûrement les tours de parole en un monologue fluide. Cette page résout les deux problèmes : chaque profil est conçu spécifiquement pour la diarisation, et le mode **per-segment** ne montre **jamais** les labels au LLM.

## Sommaire
- [Quand l'utiliser](#quand-lutiliser)
- [Profils intégrés](#profils-intégrés)
  - [Synthèse](#synthèse)
  - [Chapitrage](#chapitrage)
  - [Correction ASR contextuelle](#correction-asr-contextuelle)
- [Profils personnalisés](#profils-personnalisés)
- [Configuration des fournisseurs](#configuration-des-fournisseurs)
- [Utilisation depuis la fenêtre Transcribe](#utilisation-depuis-la-fenêtre-transcribe)
- [Utilisation en CLI](#utilisation-en-cli)
- [Stockage et sécurité](#stockage-et-sécurité)
- [Latence et coût](#latence-et-coût)
- [Dépannage](#dépannage)

---

## Quand l'utiliser

Probablement utile si vous diarisez régulièrement des **réunions, interviews, podcasts, cours**. Le brut diarisé est fidèle mais rarement le livrable final — vous voulez une synthèse rapide, un sommaire chapitré navigable, ou une transcription nettoyée des erreurs ASR évidentes sans ré-écrire la conversation.

**Pas utile** si la diarisation est courte ou déjà curée, ou si vous avez besoin d'une sortie déterministe octet pour octet (transcripts juridiques/forensiques).

---

## Profils intégrés

Trois profils livrés avec dictee. Ils sont en lecture seule, mais peuvent être **dupliqués** pour personnaliser le prompt ou les valeurs par défaut.

### Synthèse

- **Mode** : `global` — un seul appel LLM, transcription complète envoyée d'un bloc.
- **Sortie** : Markdown structuré avec les sections **Summary / Decisions / Action items / Open questions** — le prompt demande au LLM de traduire chaque titre dans la langue de la transcription (transcription FR → « Résumé / Décisions / Actions à faire / Questions ouvertes », EN → « Summary / Decisions / … », allemand → « Zusammenfassung / Entscheidungen / … », etc.).
- **Défauts** : Ollama local + `gemma3:4b`.
- **Latence** : ~3-10 s pour 30 min de transcription.

Le prompt impose la fidélité (rien d'inventé, rien de reformulé) et écrit `_Aucun_` quand une section est vide.

### Chapitrage

- **Mode** : `global`.
- **Sortie** : liste `[HH:MM:SS] Titre (3-7 mots)`, environ 1 chapitre toutes les 2-5 minutes.
- **Défauts** : Ollama local + `gemma3:4b`.
- **Latence** : ~3-8 s.

Combiné avec la synchro bidirectionnelle texte ↔ slider audio, un clic sur un chapitre saute directement à ce point dans la lecture.

### Correction ASR contextuelle

- **Mode** : `per-segment` — un appel LLM par tour de parole, avec le segment précédent en contexte.
- **Sortie** : transcription diarisée reconstituée au format `[start - end] Speaker N: text`, avec corrections appliquées au texte uniquement.
- **Défauts** : Ollama local + `gemma3:4b`.
- **Latence** : proportionnelle à N segments. Environ `N × 1-2 s` sur `gemma3:4b`. Une réunion 30 min avec 60 tours ≈ 1-2 minutes.

Le LLM **ne voit jamais les labels de locuteur** — ils sont retirés avant chaque appel et réattachés après. Impossible donc pour le modèle de fusionner ou mal attribuer les tours.

> **Surcharges par machine sur les profils intégrés.** Les profils intégrés sont en lecture seule, mais vous pouvez modifier leur `default_provider_id` et `default_model` depuis le dialog : la surcharge est persistée sous `builtin_overrides` dans `~/.config/dictee/llm-profiles.json`. Le name, le mode et le prompt restent figés — une réinstallation remet toujours la version canonique tout en préservant vos choix fournisseur/modèle.

---

## Profils personnalisés

Dans `Configuration → LLM Diarization → Gérer les profils…` vous pouvez :

- **Ajouter** un profil neuf à partir d'un squelette (`<role>` / `<instructions>` / `<input>`).
- **Dupliquer** un profil intégré pour personnaliser son prompt sans perdre l'original.
- **Modifier / Supprimer** vos propres profils.
- **Importer / Exporter** un profil sous forme de fichier JSON unique (pratique pour partager des prompts entre machines).

Variables disponibles dans le prompt :

| Variable | Contenu |
|----------|---------|
| `{TRANSCRIPT}` | Transcription complète formatée (ou texte d'un seul segment en mode per-segment) |
| `{PREVIOUS_SEGMENT}` | Texte du segment précédent (mode per-segment uniquement) |
| `{DICTIONARY}` | Dictionnaire utilisateur, si fourni en CLI |

---

## Configuration des fournisseurs

`Configuration → LLM Diarization → Gérer les fournisseurs…` supporte trois types de protocole derrière un menu **Preset** curé :

| Type | Endpoint | Auth | Listing modèles |
|------|----------|------|-----------------|
| **Ollama** | `http://host:port` (par défaut `localhost:11434`, ou `https://ollama.com` pour Ollama Cloud) | clé API optionnelle (Cloud uniquement) | `GET /api/tags` |
| **OpenAI-compatible** | URL terminant par `/v1` (OpenAI, Groq, Together, Mistral, vLLM, LM Studio, Jan…) | `Bearer <api-key>` | `GET /v1/models` |
| **Anthropic** | `https://api.anthropic.com` | `x-api-key` | `GET /v1/models` |

L'ajout d'un fournisseur ouvre un dialog avec un **combo Preset** qui pré-remplit type / URL / schéma d'auth :

- **Ollama (local)** — `http://localhost:11434`
- **Ollama Cloud** — `https://ollama.com` (clé API requise)
- **LM Studio** — `http://localhost:1234/v1`
- **Jan** — `http://localhost:1337/v1`
- **vLLM** — `http://localhost:8000/v1`
- **OpenAI** — `https://api.openai.com/v1`
- **Groq** — `https://api.groq.com/openai/v1`
- **Google Gemini** — endpoint compatible OpenAI
- **Anthropic** — `https://api.anthropic.com`

Le **champ clé API est toujours éditable** (Ollama Cloud en a besoin ; Ollama local non). Bouton **Test** dans la liste : dictée ouvre une popup avec la **liste complète des modèles** récupérée en live depuis le serveur (et plus juste un décompte) — pratique pour vérifier le nom exact du modèle que vous saisirez ensuite dans un profil.

Un en-tête `User-Agent: dictee/1.3 …` est envoyé par défaut sur chaque appel HTTP, pour que les endpoints front-Cloudflare (Groq, Anthropic) ne renvoient pas 403 sur l'UA brut d'urllib.

Vous pouvez ajouter autant de fournisseurs que voulu et en supprimer n'importe lequel — aucun n'est en dur non-supprimable.

---

## Utilisation depuis la fenêtre Transcribe

1. Ouvrez `dictee-transcribe`, chargez un fichier audio (ou **glissez-déposez** un fichier sur la fenêtre — `mp3 / wav / flac / ogg / m4a / opus / aac / webm / mp4 / mkv / wma`), et lancez une **diarisation**.
2. Cliquez **LLM analysis…** à côté des boutons **Export**.
3. Choisissez un **Profil** — le dialog auto-sélectionne le fournisseur et le modèle préférés du profil. Surchargez si besoin ; le bouton **🔄 Refresh** à côté du combo Modèle relance la récupération de la liste live avec un retour visuel explicite (chargement / succès / erreur). Quand vous changez de fournisseur, un indice orange apparaît si l'auto-load échoue — fini la liste vide silencieuse.
4. Cliquez **Generate**. Un nouvel onglet `LLM: <profil>` est créé **immédiatement** avec un spinner braille (`⠋⠙⠹⠸…`) sur son titre ; le spinner s'arrête à l'arrivée du résultat. En cas d'erreur, l'onglet vide est jeté automatiquement.
5. La progression s'affiche dans le dialog (indéterminée pour `global`, compteur par segment pour `per-segment`).
6. Lancez **plusieurs analyses** sur la même transcription — chacune dans son propre onglet.
7. Cliquez **Export…** sur un onglet LLM pour sauver le résultat en **Markdown** ou **PDF** avec nom de fichier et dossier cible éditables (PDF rendu via `QTextDocument.setMarkdown()` + `QPrinter`).

> **Les noms de locuteurs sont transmis au LLM.** Si vous avez renommé `Speaker 1 → Alice` dans l'accordéon de renommage, le modèle reçoit `[Alice]` au lieu de `[Speaker 1]` — utile quand le prompt demande « qui a dit quoi » ou des actions par locuteur.

Le dialog réutilise les **segments diarisés stockés sur l'onglet actif** — lancer l'analyse sur l'onglet d'origine analyse les données diarisées telles quelles, même si vous avez modifié le texte affiché à la main.

---

## Utilisation en CLI

La même logique est disponible en standalone via `dictee-diarize-llm` :

```bash
# Lister les profils et fournisseurs disponibles
dictee-diarize-llm --list-profiles
dictee-diarize-llm --list-providers

# Pinger un fournisseur et lister ses modèles
dictee-diarize-llm --test-provider ollama-local

# Lancer un profil sur un fichier diarize (stdout = résultat)
dictee-diarize-llm --profile synthese --input reunion.txt > synthese.md

# Surcharger le fournisseur / modèle
dictee-diarize-llm --profile synthese \
                   --provider mon-openai \
                   --model gpt-4o-mini \
                   --input reunion.txt

# Entrée par stdin
dictee-transcribe-diarize reunion.wav | dictee-diarize-llm --profile chapitrage
```

Le CLI parse le format `[X.XXs - Y.YYs] Speaker N: text` produit par `transcribe-diarize` et `transcribe-diarize-batch`.

---

## Stockage et sécurité

| Fichier | Rôle | Permissions |
|---------|------|-------------|
| `~/.config/dictee/llm-providers.json` | Fournisseurs définis par l'utilisateur (URL + clé API) | `0600` |
| `~/.config/dictee/llm-profiles.json` | Profils définis par l'utilisateur (prompts + défauts) | `0600` |

Les profils et fournisseurs intégrés ne sont **jamais écrits dans ces fichiers** — ils sont en dur dans `/usr/bin/dictee-diarize-llm`, donc une réinstallation les remet toujours.

> **Les clés API sont stockées en clair** en mode `0600` (lecture propriétaire uniquement). Suffisant pour un usage perso, mais **ne partagez pas ces fichiers** sans avoir d'abord retiré le champ `api_key`. Le bouton Exporter le fait automatiquement ; les copies manuelles non.

---

## Latence et coût

**Local (Ollama)** — gratuit, mais limité par la VRAM :

| Modèle | VRAM | Tokens/s (GPU 8 Go) | Qualité (test FR) |
|--------|------|---------------------|-------------------|
| `gemma3:1b` | ~1,5 Go | ~90 | ⚠ rate les accents |
| `gemma3:4b` | ~3 Go | ~11 | ✅ recommandé |
| `qwen3.5:4b` | ~3 Go | ~11 | ✅ nécessite `--think=false` |

**Important** : sur un GPU 8 Go, Gemma 3 4B seul consomme ~4,3 Go. **Lancez la diarisation d'abord, puis l'analyse LLM** — la diarisation libère sa VRAM avant le call LLM. Vouloir garder Parakeet chargé pendant un appel Ollama Gemma 3 4B finit en OOM.

**Distant (OpenAI / Anthropic)** — instantané, mais facturé au token. Une transcription 30 min ≈ 8 000-15 000 tokens selon la densité de paroles.

---

## Dépannage

**« No diarized segments available »** — l'onglet actif n'a pas de segments attachés. Lancez une diarisation (pas seulement une transcription), ou revenez à l'onglet d'origine si vous avez ajouté des onglets d'analyse depuis.

**« Failed: Network error: … »** — fournisseur injoignable. Pour Ollama : `systemctl --user status ollama` et `curl http://localhost:11434/api/tags`. Pour les distants : vérifier clé API + URL.

**OOM en cours d'analyse** (mode per-segment) — Gemma 3 4B + Parakeet a dépassé le GPU. Choix : modèle plus petit (`gemma3:1b`), `OLLAMA_NUM_GPU=0` pour pousser le LLM en CPU, ou fermer l'onglet de diarisation avant de lancer le LLM.

**Sortie tronquée** — les profils Anthropic ont `max_tokens=4096` par défaut. Pour des synthèses très longues (rare), dupliquez le profil et augmentez la valeur dans le JSON.

**`HTTP 403` depuis Groq / endpoints front-Cloudflare** — corrigé en v1.3 : dictée envoie désormais un en-tête `User-Agent: dictee/1.3 …` sur chaque appel pour que l'UA brut d'urllib ne soit plus bloqué. Si vous voyez toujours un 403, vérifiez la clé API.

**Le changement de fournisseur a perdu la liste des modèles** — avant la v1.3, le dialog échouait silencieusement au changement de fournisseur. Désormais un indice orange apparaît, et vous pouvez cliquer **🔄** à côté du combo Modèle pour relancer la récupération.

**Profil/Fournisseur introuvable après édition** — vérifiez que vous avez cliqué **Save & Close** dans le dialog de gestion. Cancel jette les éditions en mémoire.
