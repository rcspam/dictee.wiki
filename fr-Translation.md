🌐 Langue : [English](Translation) | **Français**

# Traduction

dictée supporte **5 backends de traduction**, du 100 % offline (Canary, LibreTranslate, Ollama) au cloud (Google, Bing). La traduction est optionnelle — dictée transcrit d'abord avec votre [backend ASR](fr-ASR-Backends), puis traduit optionnellement le résultat avant de le coller dans l'application active.

Choisir un backend de traduction est un compromis entre **confidentialité** (offline vs cloud), **couverture linguistique** (4 à 130+), **qualité** (LLM vs MT statistique), et **coût matériel** (CPU vs GPU vs API externe). Cette page compare les cinq options et vous aide à choisir.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/translate_page.gif" alt="Onglet Traduction passant en boucle sur Google, Bing, LibreTranslate et Ollama" width="900">
</p>

## Table des matières
- [Traduire un fichier audio (dictee-transcribe)](#traduire-un-fichier-audio-dictee-transcribe)
- [Comparatif des backends](#comparatif-des-backends)
- [Matrice de confidentialité](#matrice-de-confidentialité)
- [Canary-1B intégré](#canary-1b-intégré)
- [LibreTranslate (auto-hébergé)](#libretranslate)
- [Ollama (LLM local)](#ollama)
- [Google Translate](#google-translate)
- [Bing Translator](#bing-translator)
- [Changement de backend](#changement-de-backend)
- [Sélection langue source & cible](#sélection-langue-source--cible)
- [Continuation + traduction](#continuation--traduction)
- [Mode éphémère permanent](#mode-éphémère-permanent)

---

## Traduire un fichier audio (dictee-transcribe)

Quand tu transcris un fichier (`.wav`, `.mp3`, `.m4a`…) via la fenêtre **dictee-transcribe**, un **pad Translate** orange apparaît à droite, sous le pad violet Transcribe. Il est totalement indépendant du flow dictation live (raccourci → coller dans l'app actif) — chaque pad mémorise ses propres choix dans QSettings et **n'écrit pas dans `dictee.conf`**, ce qui garantit que ton raccourci de dictée garde sa configuration.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/transcribe-translate-window.png" alt="Fenêtre dictee-transcribe avec le pad Translate orange visible à droite" width="900">
</p>

### Le pad Translate

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/transcribe-translate-pad.png" alt="Pad Translate : Auto-translate, Backend, Translate to, Backend settings, bouton Translate" width="900">
</p>

Quatre contrôles, gauche vers droite :

- **Auto-translate the transcription** *(toggle)* — si activé, la traduction se déclenche automatiquement dès qu'une transcription se termine (utile si tu enchaînes plusieurs fichiers à traduire dans la même langue).
- **Backend** *(combo)* — quatre choix :
  - **Google (cloud)** — outil `trans` (translate-shell), 130+ langues, rapide, **texte envoyé à Google** ;
  - **Bing (cloud)** — même outil, 100+ langues, fallback automatique si Google rate-limite, **texte envoyé à Microsoft** ;
  - **Ollama** — LLM local (typiquement `translategemma:4b`), 55 langues, qualité excellente, 100 % offline ;
  - **LibreTranslate** — service auto-hébergé local, 30+ langues, 100 % offline.
  Le tag `(cloud)` est explicite pour les deux premiers — pratique si tu transcris des données sensibles et veux savoir d'un coup d'œil si le texte sort de la machine.
- **Translate to** *(combo)* — **40 langues** par défaut (anglais, français, allemand, espagnol, italien, portugais, néerlandais, polonais, russe, ukrainien, japonais, coréen, chinois, arabe, hébreu, hindi, etc.). La liste **se filtre dynamiquement** quand tu choisis LibreTranslate : seules les langues réellement chargées dans ton conteneur LT (`LT_LOAD_ONLY=…`) restent sélectionnables.
- **Backend settings…** *(bouton)* — raccourci vers la page de configuration du backend choisi dans `dictee-setup` (utile pour pull un modèle Ollama manquant ou ajuster l'URL LT).

À droite, le **gros bouton orange Translate** lance la traduction du tab actif. Pas besoin de combo « langue source » : dictée détecte automatiquement la langue du texte transcrit (`_detect_language()`), peu importe la langue de l'audio.

### Résultat dans un onglet séparé

La traduction tombe dans un **nouvel onglet** `Translation: <code-langue>` à côté de la transcription. **L'onglet original n'est jamais modifié** — tu peux donc traduire vers plusieurs langues différentes en gardant chaque résultat dans son propre tab, et utiliser **Export…** pour sauver l'un ou l'autre indépendamment.

Si la source pour la traduction est un onglet déjà traduit, dictée prend systématiquement le **tab original** (la transcription brute) comme source — pas de cascade EN→FR→DE qui dégraderait la qualité.

### Persistence per-file vs dictation

Les choix Backend / Translate to du pad sont persistés en **QSettings** (`~/.config/dictee/transcribe.conf` côté Qt) sous les clés `translate/backend` et `translate/target_lang`. Ils ne s'appliquent **qu'à la fenêtre dictee-transcribe**. Le raccourci dictation (`dictee --translate`) reste piloté par `DICTEE_TRANSLATE_BACKEND` / `DICTEE_LANG_TARGET` dans `dictee.conf` — voir [Sélection langue source & cible](#sélection-langue-source--cible) plus bas.

---

## Comparatif des backends

| Backend | Offline | Langues | Latence | Qualité | Matériel |
|---------|---------|---------|---------|---------|----------|
| **Canary-1B** | ✅ | 25 ↔ EN (48 paires) | Intégré à l'ASR | Excellente | GPU requis |
| **LibreTranslate** | ✅ | 30+ | 0,1–0,3 s | Bonne | CPU (modèle 1 Go) |
| **Ollama (translategemma)** | ✅ | 55 langues | 1–3 s | Excellente | GPU recommandé |
| **Google Translate** | ❌ | 130+ | 0,2–0,7 s | Excellente | Aucun (via `trans`) |
| **Bing Translator** | ❌ | 100+ | 1,7–2,2 s | Très bonne | Aucun (via `trans`) |

**Canary est spécial** : c'est un backend ASR qui traduit *aussi* dans la même passe avant. Si vous utilisez Canary comme backend ASR et activez `--translate`, il n'y a pas d'étape de traduction séparée. Voir [Canary-1B intégré](#canary-1b-intégré) ci-dessous.

---

## Matrice de confidentialité

| Backend | Audio reste local | Texte reste local | Nécessite internet |
|---------|-------------------|-------------------|--------------------|
| **Canary-1B** | ✅ | ✅ | ❌ |
| **LibreTranslate** (auto-hébergé) | ✅ | ✅ | ❌ |
| **Ollama** | ✅ | ✅ | ❌ |
| **Google Translate** | ✅ (ASR local) | ❌ envoyé à Google | ✅ |
| **Bing Translator** | ✅ (ASR local) | ❌ envoyé à Microsoft | ✅ |

L'audio est **toujours transcrit localement** (c'est tout l'intérêt de dictée). Seul le *texte* transcrit est envoyé à l'extérieur si vous utilisez Google ou Bing.

Pour les dictées contenant des informations sensibles (identifiants, données médicales, secrets entreprise), restez sur Canary / LibreTranslate / Ollama.

---

## Canary-1B intégré

Canary-1B v2 transcrit et traduit en une **seule passe forward** — la traduction n'est pas un réseau séparé, c'est le même décodeur re-prompté avec un token de langue cible.

**Paires supportées :** 25 langues européennes ↔ **anglais** (48 paires : 24 → EN + EN → 24).

| Direction | Langues |
|-----------|---------|
| X → EN | chacune des 24 langues non-anglaises supportées → anglais |
| EN → X | anglais → chacune des 24 langues non-anglaises supportées |

Set supporté (mêmes 25 que Parakeet) : EN, FR, DE, ES, IT, PT, NL, UK, RU, PL, CS, SK, SL, HR, BG, RO, HU, EL, ET, LV, LT, FI, SV, DA, MT.

> **Note :** les paires non-anglaises (p. ex. FR → DE) ne sont pas supportées en une passe. Utilisez Ollama ou LibreTranslate si vous avez besoin de paires de langues arbitraires.

**Configuration :**

```bash
# 1. Basculer l'ASR sur Canary
dictee-switch-backend asr canary

# 2. Utiliser --translate (Canary est auto-sélectionné comme backend de traduction)
DICTEE_LANG_SOURCE=fr DICTEE_LANG_TARGET=en dictee --translate
```

**Compromis :**
- Meilleure qualité de traduction parmi les options offline
- Hub anglais uniquement : les paires non-anglaises nécessitent une traduction en deux étapes (FR → EN → DE)
- Nécessite ~5 Go VRAM (GPU seul — CPU impraticable)

---

## LibreTranslate

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-libretranslate.png" alt="Setup — backend LibreTranslate avec sélecteur de langues + contrôles purge/stop" width="880">
</p>

[LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) est un service MT auto-hébergé utilisant les modèles Argos Translate. dictée s'intègre avec une instance LibreTranslate locale (par défaut `http://localhost:5000`).

**Configuration via Docker :**

```bash
# Minimal (anglais + 1 langue, ~600 Mo RAM)
docker run -d --name libretranslate \
  -p 5000:5000 \
  -e LT_LOAD_ONLY=en,fr,es,de \
  -v libretranslate-models:/home/libretranslate/.local/share/argos-translate \
  libretranslate/libretranslate:latest

# Complet (toutes les 30+ langues, ~4 Go RAM)
docker run -d --name libretranslate \
  -p 5000:5000 \
  libretranslate/libretranslate:latest
```

L'[assistant de configuration](fr-Installation) peut :
- Lancer le conteneur Docker LibreTranslate pour vous
- **Purger les modèles inutilisés** (nouveau en v1.3) via un bouton dans l'onglet Traduction
- Afficher la **taille du volume** de façon asynchrone (rafraîchi à l'ouverture du dialogue)

**Basculer sur LibreTranslate :**

```bash
dictee-switch-backend translate libretranslate
```

**Compromis :**
- 100 % local, 100 % open source
- Qualité correcte pour les langues européennes (modèles Argos)
- Qualité inférieure à Google/Ollama sur les paires exotiques

---

## Ollama

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-ollama-ok.png" alt="Setup — backend Ollama avec sélecteur de modèle et toggle Force CPU" width="880">
</p>

[Ollama](https://ollama.com) exécute un LLM local (`translategemma` par défaut — un Gemma 3 fine-tuné pour la traduction, couvrant 55 langues) via des prompts structurés. Depuis la v1.3, le prompt est strictement structuré en JSON pour éviter les hallucinations.

**Configuration rapide :**

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull translategemma
```

**Basculer sur Ollama :**

```bash
dictee-switch-backend translate ollama
```

dictée envoie un prompt du type :

```
You are a translation engine. Translate the following text from {source} to {target}.
Return ONLY valid JSON: {"translation": "..."}
Source text: "{text}"
```

**Modèles recommandés** (ordonnés par VRAM) :

| Modèle | Taille | VRAM | Latence | Qualité |
|--------|--------|------|---------|---------|
| `translategemma` (défaut — 4B, 55 langues) | 3,3 Go | ~4 Go | 1–3 s | Excellente |
| `translategemma:12b` (12B) | 8 Go | ~10 Go | 5–7 s | Meilleure |

**Compromis :**
- Meilleure qualité offline sur n'importe quelle paire de langues
- Plus lent que Canary/LibreTranslate (inférence LLM)
- Nécessite qu'Ollama tourne (processus séparé)
- Empreinte VRAM plus importante si vous faites aussi l'ASR sur GPU

Guide complet : [Ollama-Setup](fr-Ollama-Setup).

---

## Google Translate

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-google.png" alt="Setup — backend Google Translate (défaut)" width="880">
</p>

Google Translate est accédé via l'outil ligne de commande `trans` (paquet `translate-shell`). Pas de clé API nécessaire — utilise l'endpoint web public.

**Basculer sur Google :**

```bash
dictee-switch-backend translate google
```

**Compromis :**
- 130+ langues (couverture la plus large)
- Option cloud la plus rapide (0,2–0,7 s)
- **Texte envoyé aux serveurs Google** (non privé)
- Peut atteindre les limites de taux en usage intensif (dictée bascule sur Bing automatiquement)

---

## Bing Translator

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-bing.png" alt="Setup — backend Bing Translator" width="880">
</p>

Même outil `translate-shell`, backend différent :

```bash
dictee-switch-backend translate bing
```

**Compromis :**
- 100+ langues
- Légèrement plus lent que Google (1,7–2,2 s)
- **Texte envoyé aux serveurs Microsoft** (non privé)
- Utilisé comme fallback automatique quand Google limite le taux

---

## Changement de backend

Aucun redémarrage nécessaire :

```bash
dictee-switch-backend status
# → ASR: parakeet (dictee.service, active)
# → Translate: google (trans)

# Changer uniquement la traduction
dictee-switch-backend translate ollama

# Lister tous les disponibles
dictee-switch-backend list
```

Le [Tray-Icon](fr-Tray-Icon), le [Plasmoid-Widget](fr-Plasmoid-Widget), et l'[assistant de configuration](fr-Installation) incluent tous des sous-menus pour les backends de traduction.

---

## Sélection langue source & cible

Deux variables d'environnement contrôlent la paire de traduction :

```bash
# Langue source (ce que vous parlez)
export DICTEE_LANG_SOURCE=fr

# Langue cible (ce qui est collé)
export DICTEE_LANG_TARGET=en

# Puis déclencher la traduction
dictee --translate
```

Valeurs par défaut :
- **`DICTEE_LANG_SOURCE`** : hérité de `$LANG` / `$LC_ALL`. Pour locale française, défaut `fr`.
- **`DICTEE_LANG_TARGET`** : `en` (anglais).

Configuration persistante : mettez les exports dans `~/.config/dictee.conf` ou configurez via **Setup Wizard → Traduction → Langue cible**.

Les langues cibles supportées dépendent du backend : Canary = 25 (mais seulement ↔ EN, 48 paires), LibreTranslate = 30+, Ollama = toutes, Google/Bing = 100+. L'assistant affiche la liste dynamique depuis `dictee-translate-langs <backend>`.

---

## Continuation + traduction

Le [tampon de continuation](fr-Numbers-Dates-Continuation#tampon-de-continuation) (dire le mot déclencheur au début d'une nouvelle dictée pour continuer la phrase précédente) fonctionne avec la traduction **avec un bémol** : c'est la sortie *traduite* de la dictée précédente qui est continuée, pas la source brute. Exemple :

```
Dictée 1 (FR → EN traduit) :
  Parlé : "La réunion commence à quatorze heures"
  Sortie traduite collée : "The meeting starts at two"

Dictée 2 avec continuation (FR → EN) :
  Parlé : "minuscule p.m."
  La continuation fusionne avec : "The meeting starts at two" (EN, pas FR)
  Collé final : "The meeting starts at two p.m."
```

dictée préserve correctement les espaces à travers la frontière de continuation (corrigé en v1.3-beta5).

---

## Mode éphémère permanent

`DICTEE_TRANSLATE=1` n'est **jamais persisté** dans `dictee.conf`. Le flag `--translate` et sa variable d'environnement sont toujours éphémères : ils s'appliquent uniquement à l'invocation actuelle.

C'est un choix de design délibéré — les raccourcis dictate-only et dictate-translate sont pensés pour être indépendants. Persister `DICTEE_TRANSLATE=1` ferait silencieusement traduire les dictées "normales" jusqu'à désactivation manuelle, ce qui est un piège UX déroutant.

Pour activer la traduction par défaut, utilisez le raccourci clavier `--translate` (associé par défaut à côté du raccourci dictate) plutôt que de changer `dictee.conf`.

---

## Étapes suivantes

- [Ollama-Setup](fr-Ollama-Setup) — approfondissement install Ollama, modèles, prompts
- [ASR-Backends](fr-ASR-Backends) — Canary ASR + traduction en une passe
- [Keyboard-Shortcuts](fr-Keyboard-Shortcuts) — associer le raccourci translate
- [CLI-Reference](fr-CLI-Reference) — toutes les variantes du flag `--translate`
