🌐 Langue : [English](dev-LLM-Diarization) | **Français**

# Analyse LLM de la diarisation — référence développeur

Intro utilisateur : [fr-LLM-Diarization](fr-LLM-Diarization).

## Stockage & permissions

| Fichier | Rôle | Permissions |
|---|---|---|
| `~/.config/dictee/llm-providers.json` | Providers définis par l'utilisateur (URL + API key) | `0600` |
| `~/.config/dictee/llm-profiles.json` | Profils utilisateur + `builtin_overrides` | `0600` |

Les built-ins **ne sont jamais écrits** dans ces fichiers — ils sont hardcodés dans `/usr/bin/dictee-diarize-llm`. Une réinstallation les restaure. Les overrides built-in (`default_provider_id` / `default_model`) sont persistés sous `builtin_overrides` ; nom, mode et prompt restent figés.

> **Les clés API sont stockées en clair** en mode `0600` (lecture propriétaire seul). Ne partage pas ces fichiers sans virer le champ `api_key` d'abord. Le bouton Export le fait ; les copies manuelles non.

## Protocoles providers

| Type | Endpoint | Auth | Listing modèles |
|---|---|---|---|
| **Ollama** | `http://host:port` (`localhost:11434`, ou `https://ollama.com` pour Cloud) | Bearer optionnel (Cloud) | `GET /api/tags` |
| **OpenAI-compatible** | URL finissant par `/v1` (OpenAI, Groq, Together, Mistral, vLLM, LM Studio, Jan…) | `Bearer <api-key>` | `GET /v1/models` |
| **Anthropic** | `https://api.anthropic.com` | `x-api-key` | `GET /v1/models` |

Header `User-Agent: dictee/1.3 …` envoyé sur chaque appel HTTP pour ne pas se faire 403 par Cloudflare (Groq, Anthropic).

## Variables de prompt

| Variable | Contenu |
|---|---|
| `{TRANSCRIPT}` | Transcription complète formattée (ou texte du segment courant en mode per-segment) |
| `{PREVIOUS_SEGMENT}` | Texte du segment précédent (per-segment uniquement) |
| `{DICTIONARY}` | Dictionnaire utilisateur, fourni via CLI |

## Forçage de la langue de sortie

La sortie est forcée sur `DICTEE_LANG_SOURCE` (lu depuis `dictee.conf`) via deux couches :

1. **System prompt** envoyé via le champ `system` de l'API (Ollama `system`, OpenAI `role: system`, Anthropic `system`) :
   > "You MUST write the entire response in {LANG}. Never reply in another language…"
2. **Suffix ajouté au prompt utilisateur**, dernière chose lue par le modèle avant génération :
   > "IMPORTANT: Write your entire response in {LANG}, regardless of the language of the transcript above…"

En pratique, le system prompt seul était insuffisant sur les petits modèles (Gemma 4B, Groq gpt-oss) qui suivaient la langue du transcript. Le suffix user prompt fixe ça de façon fiable.

Code : `_lang_system_prompt()` et `_lang_user_suffix()` dans `dictee-diarize-llm.py`.

## Mode per-segment

Le profil `Correction ASR` utilise `per-segment`. dictée :
1. Retire les labels locuteur avant chaque appel (le LLM ne voit jamais `[Speaker N]` — impossible de fusionner ou attribuer faussement)
2. Envoie le texte du segment + `{PREVIOUS_SEGMENT}` comme contexte
3. Réattache les labels en sortie, gardant le format `[X.XXs - Y.YYs] Speaker N: texte` compatible `DIARIZE_RE`

Un segment qui échoue retombe sur le texte original, avec un warning stderr.

## Usage CLI

```bash
# Lister
dictee-diarize-llm --list-profiles
dictee-diarize-llm --list-providers

# Tester la connectivité + dumper la liste des modèles
dictee-diarize-llm --test-provider ollama-local

# Lancer un profil
dictee-diarize-llm --profile synthese --input meeting.txt > summary.md

# Override provider / modèle
dictee-diarize-llm --profile synthese \
                   --provider my-openai \
                   --model gpt-4o-mini \
                   --input meeting.txt

# Pipe stdin
transcribe-diarize meeting.wav | dictee-diarize-llm --profile chapitrage
```

Le CLI parse le format `[X.XXs - Y.YYs] Speaker N: texte` produit par `transcribe-diarize` et `transcribe-diarize-batch`.

## Latence & VRAM

**Local (Ollama)** — gratuit, VRAM-bound :

| Modèle | VRAM | Tokens/s (GPU 8 GB) | Qualité (FR) |
|---|---|---|---|
| `gemma3:1b` | ~1,5 GB | ~90 | ⚠ rate des accents |
| `gemma3:4b` | ~3 GB | ~11 | ✅ défaut recommandé |
| `qwen3.5:4b` | ~3 GB | ~11 | ✅ nécessite `--think=false` |

Sur 8 GB : Gemma 3 4B seul consomme ~4,3 GB. **Lance la diarisation d'abord, puis le LLM** — Parakeet libère sa VRAM avant l'appel LLM.

**Remote (OpenAI / Anthropic)** — instant, facturé au k-token. Transcription 30 min ≈ 8 000–15 000 tokens selon la densité de tours.

## Chargement du module

`/usr/bin/dictee-diarize-llm` n'a **pas d'extension `.py`**, ce qui fait que `importlib.util.spec_from_file_location()` retourne `None`. dictée utilise un `SourceFileLoader` explicite + `spec_from_loader` pour charger le module depuis setup / transcribe.

## Dépannage

| Symptôme | Cause / fix |
|---|---|
| **« No diarized segments available »** | L'onglet actif n'a pas de segments. Lance une diarisation d'abord, ou retourne à l'onglet d'origine. |
| **« Failed: Network error: … »** | Provider injoignable. Pour Ollama, `systemctl --user status ollama` + `curl http://localhost:11434/api/tags`. Remote : vérifier API key + URL. |
| **OOM en cours d'analyse** (per-segment) | Gemma 3 4B + Parakeet ont dépassé la GPU. Utilise `gemma3:1b`, set `OLLAMA_NUM_GPU=0`, ou ferme l'onglet diarize avant le LLM. |
| **Sortie tronquée** | Profils Anthropic défaut `max_tokens=4096`. Duplique et bump. |
| **`HTTP 403` de Groq** | Corrigé depuis v1.3 via header `User-Agent: dictee/1.3 …`. Si toujours 403, revérifie l'API key. |
| **Liste modèles vide après changement de provider** | Pre-1.3 fail silencieux. Maintenant un hint orange apparaît + clique 🔄 pour retry. |
| **Liste modèles vide à l'ouverture du dialog** | Pre-rc3 nécessitait Refresh manuel. Depuis rc3, auto-peuplée via `QTimer.singleShot(0, …)` dans `LLMProcessDialog.__init__` et `LLMProfileEditDialog.__init__`. |
| **Profile/Provider absent après édition** | Save & Close pas cliqué. Cancel ne persiste pas les modifs in-memory. |

## Voir aussi

- [fr-LLM-Correction](fr-LLM-Correction) — l'étape LLM par-dictée du pipeline en 12 étapes (feature différente)
- [fr-Ollama-Setup](fr-Ollama-Setup) — installer Ollama + pull les modèles
- [fr-dev-Diarization](fr-dev-Diarization) — internals de la diarisation (sortformer, pipeline chunked)
