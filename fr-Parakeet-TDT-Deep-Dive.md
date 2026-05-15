🌐 Langue : [English](Parakeet-TDT-Deep-Dive) | **Français**

# Parakeet-TDT en profondeur

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/logos/parakeet.svg" alt="Logo Parakeet" width="120">
</p>

**Parakeet-TDT 0.6B v3** est le backend ASR par défaut et recommandé de dictée. C'est un modèle NVIDIA NeMo avec un **encodeur FastConformer** et un **décodeur Token-and-Duration Transducer (TDT)**, exporté en ONNX et distribué via le dépôt Hugging Face [istupakov/parakeet-tdt-0.6b-v3-onnx](https://huggingface.co/istupakov/parakeet-tdt-0.6b-v3-onnx).

Il gère **25 langues européennes** avec ponctuation et capitalisation natives, tourne sur CPU comme sur GPU, et c'est ce que `dictee` déclenche quand vous appuyez sur votre raccourci après une install propre. Cette page couvre l'architecture, les langues supportées, les caractéristiques VRAM, les limites pratiques de durée et les défauts connus du modèle.

## Table des matières
- [Architecture](#architecture)
- [Langues supportées (25)](#langues-supportées)
- [Pipeline audio](#pipeline-audio)
- [Utilisation VRAM & limites durée](#utilisation-vram--limites-durée)
- [Ponctuation & capitalisation natives](#ponctuation--capitalisation-natives)
- [Défauts connus](#défauts-connus)
  - [Premier mot perdu](#premier-mot-perdu)
  - [Fausse détection cyrillique sur audio FR court](#fausse-détection-cyrillique)
- [Hotwords (planifié v1.4)](#hotwords-planifié-v14)
- [Arborescence des fichiers](#arborescence-des-fichiers)
- [Benchmarks](#benchmarks)

---

## Architecture

Parakeet-TDT utilise une architecture à deux étages :

```
Audio (16 kHz mono)
   ↓
Mel-spectrogramme (128 bins, fenêtre 25 ms, hop 10 ms)
   ↓
┌──────────────────────────────────┐
│ Encodeur FastConformer (~400M)   │
│  - Sous-échantillonnage conv     │
│  - Blocs Conformer × 17          │
│  - Sortie : embeddings acoust.   │
└──────────────────────────────────┘
   ↓
┌──────────────────────────────────┐
│ Décodeur TDT (~200M)             │
│  - Réseau de prédiction (LSTM)   │
│  - Réseau joint                  │
│  - Sorties : token + durée       │
└──────────────────────────────────┘
   ↓
Vocabulaire SentencePiece (1024 tokens)
   ↓
Texte avec ponctuation native
```

L'**innovation clé** du décodeur TDT : à chaque étape il émet une paire **(token, durée)**, permettant au décodeur de sauter les frames contenant uniquement du silence/bruit. L'inférence est plus rapide qu'un transducer RNN-T classique.

Deux graphes ONNX sont chargés à l'exécution :

- `encoder-model.onnx` — encodeur FastConformer (~500 Mo)
- `decoder_joint-model.onnx` — réseaux prédiction + joint (~150 Mo)

Plus `vocab.txt` (1 K tokens, SentencePiece-BPE).

---

## Langues supportées

25 langues européennes, testées en production :

| ISO | Langue | Notes |
|-----|--------|-------|
| `en` | Anglais | Toutes les variantes (US, UK, AU) |
| `fr` | Français | Meilleure précision sur FR métropolitain |
| `de` | Allemand | |
| `es` | Espagnol | Castillan + Amérique latine |
| `it` | Italien | |
| `pt` | Portugais | PT-PT + PT-BR |
| `nl` | Néerlandais | |
| `uk` | Ukrainien | |
| `ru` | Russe | Voir [Fausse détection cyrillique](#fausse-détection-cyrillique) pour le faux positif FR→RU |
| `pl` | Polonais | |
| `cs` | Tchèque | |
| `sk` | Slovaque | |
| `sl` | Slovène | |
| `hr` | Croate | |
| `bg` | Bulgare | |
| `ro` | Roumain | |
| `hu` | Hongrois | |
| `el` | Grec | |
| `et` | Estonien | |
| `lv` | Letton | |
| `lt` | Lituanien | |
| `fi` | Finnois | |
| `sv` | Suédois | |
| `da` | Danois | |
| `mt` | Maltais | |

La langue est auto-détectée depuis l'audio — pas de sélection manuelle requise sauf si vous voulez contraindre la détection via `DICTEE_LANG_SOURCE=fr`.

Les langues non-européennes (japonais, chinois, arabe, hindi…) **ne sont pas supportées** — utilisez [faster-whisper](fr-ASR-Backends#faster-whisper) pour celles-là.

---

## Pipeline audio

Parakeet attend un **16 kHz mono** en entrée. dictée gère le rééchantillonnage automatiquement :

```
Microphone (PipeWire / PulseAudio / ALSA)
   ↓ capturé via parecord à la fréquence native (généralement 48 kHz)
   ↓
Rééchantillonnage sox à 16 kHz mono WAV
   ↓
Filtre de préemphase (α=0,97)
   ↓
STFT (n_fft=512, hop=160, win=400, fenêtre Hann)
   ↓
Banque de filtres mel (128 bins, normalisation Slaney, garde log 5,96e-8)
   ↓
Tenseur ONNX (1 × 128 × T frames)
   ↓
Encodeur + Décodeur
   ↓
Texte détokenisé
```

Le prétraitement est implémenté dans `src/audio.rs` et matche la recette de référence NeMo bit pour bit.

---

## Utilisation VRAM & limites durée

Parakeet-TDT charge le **mel-spectrogramme entier en une passe** (pas de chunking). La consommation VRAM théorique croît linéairement avec la durée audio :

| Durée audio | Taille tenseur mel | VRAM pendant encodeur | VRAM totale (modèle + mel + activations) |
|-------------|---------------------|------------------------|-------------------------------------------|
| 10 s | 128 × 1000 | ~15 Mo | ~1,2 Go |
| 1 min | 128 × 6000 | ~185 Mo | ~1,4 Go |
| 5 min | 128 × 30 000 | ~925 Mo | ~2,2 Go |
| 10 min | 128 × 60 000 | ~1,85 Go | ~3,1 Go |
| 15 min | 128 × 90 000 | ~2,7 Go | ~4,0 Go |
| 30 min | 128 × 180 000 | ~5,5 Go | ~6,8 Go |

### Le vrai plafond : bug d'attention-mask ONNX ~5:20 min (tout GPU)

En pratique, **la CLI brute `transcribe` n'atteint jamais la limite VRAM** — elle heurte d'abord un bug upstream : l'export ONNX du Parakeet-TDT v3 a un **attention-mask à shape fixe** qui plante à **~320 s (5:20 min)** avec :

```
right operand cannot broadcast on dim 3
```

**Indépendant de la VRAM** — 8 Go ou 24 Go, l'erreur est la même à la même durée. C'est un bug d'export modèle, pas un problème de pression mémoire. Le CPU est aussi touché (niveau modèle, pas runtime).

Depuis v1.3.4, `dictee-transcribe` route tout fichier plus long que la taille de chunk (180 s) via le pipeline chunked, peu importe le paquet. Chaque chunk reste bien sous le bug 320 s. Le script PTT `dictee` applique aussi un cap `4:30` sur la durée d'enregistrement live pour que le binaire `transcribe` simple qu'il invoque pour les utterances courtes ne heurte jamais le bug — voir le [Changelog](fr-Changelog#v134-stable) pour les détails.

### Plafonds VRAM théoriques (seulement pertinents sur GPU ≤ 4 Go)

Ces plafonds s'appliqueraient *si* le bug ONNX était fixé en upstream. Aujourd'hui ils ne comptent que pour les GPU à faible VRAM qui peuvent OOM sur `/pre_encode/conv/conv.0/Conv` avant d'atteindre le bug 320 s :

| VRAM disponible | Durée audio max pratique (théorique) |
|-----------------|--------------------------------------|
| 4 Go | ~5 min (proche du bug ONNX de toute façon) |
| 6 Go | ~8 min |
| 8 Go | ~10–15 min |
| 12 Go | ~20–25 min |
| 16 Go | ~35 min |
| 24 Go | ~50 min |

### Contournements

1. **`dictee-transcribe` (interface) — recommandé depuis v1.3.4.** Route automatiquement tout fichier de plus de 180 s via `transcribe-diarize-batch` (pipeline chunked, chaque chunk reste sous le bug 320 s). Pas de découpage manuel, fonctionne sur tout GPU + CPU.
2. **`transcribe-diarize-batch` directement** — même pipeline, appelable depuis la CLI avec `--chunk-sec=180`.
3. **Découper le fichier** en chunks ≤ 5 min (`sox` / `ffmpeg`) et les passer un à un à la CLI brute `transcribe`.
4. **Basculer sur Whisper** pour audio long (Whisper est chunké nativement et n'est pas affecté par le bug Parakeet).

Voir [Diarization](fr-Diarization#vram--limites-durée) pour le cas spécifique diarisation + Parakeet.

---

## Ponctuation & capitalisation natives

Contrairement à Vosk ou aux anciens modèles Whisper, Parakeet-TDT v3 produit ponctuation et capitalisation directement depuis le vocabulaire — pas de post-traitement nécessaire :

```
Audio brut : "bonjour comment allez vous aujourd'hui"
Sortie Parakeet : "Bonjour, comment allez-vous aujourd'hui ?"
```

Cela inclut :

- Ponctuation de fin de phrase `.`, `?`, `!`
- Virgules `,`
- Apostrophes `'` (pour contractions : FR « aujourd'hui », EN « it's »)
- Traits d'union `-` (mots composés : « allez-vous »)
- Guillemets `"` `"` (guillemets français)

Le pipeline de [post-traitement en 12 étapes](fr-Post-Processing-Overview) tourne quand même par-dessus pour appliquer les règles utilisateur, substitutions du dictionnaire, conversion des nombres et correction LLM optionnelle — mais la baseline de Parakeet est déjà utilisable sans rien de tout ça.

---

## Défauts connus

### Premier mot perdu

Parakeet-TDT laisse parfois tomber un **court mot initial** (un verbe monosyllabique, une préposition, ou une ponctuation) quand suivi d'une utterance plus longue. Exemple :

```
Parlé : "Oui, tout va bien"
Sortie brute : ", tout va bien"
```

C'est une limitation du modèle lui-même, pas de dictée. Du padding audio au début aide légèrement mais n'élimine pas le problème.

**Mitigation dans dictée :**
- Le [tampon de continuation](fr-Numbers-Dates-Continuation#tampon-de-continuation) compense quand le mot déclencheur de continuation est utilisé.
- Pour les commandes vocales, l'étape [Rules](fr-Rules-and-Dictionary) peut ré-injecter le mot manquant via match de pattern.

### Fausse détection cyrillique

Les utterances françaises courtes (< 2 secondes) sont parfois **détectées à tort comme du russe**, produisant une sortie en cyrillique :

```
Parlé : "bonjour" (FR)
Sortie brute : "бонжур" (translittération RU)
```

Cela arrive parce que la couche de détection auto de Parakeet a trop peu d'évidence acoustique sur des audios très courts. Le modèle retombe alors sur son *prior de langue* le plus confiant, qui pour un audio court ambigu se trouve être le russe.

**Mitigation dans dictée :**
- Définir `DICTEE_LANG_SOURCE=fr` dans `dictee.conf` pour contraindre la langue.
- Les règles regex avec patterns cyrilliques larges attrapent les confusions communes FR→RU et les ré-translittèrent (voir `rules.conf.default`).

---

## Hotwords (planifié v1.4)

Une fonctionnalité de **hotword boosting** est planifiée pour la v1.4 : la capacité à biaiser le décodeur vers des noms personnalisés, termes techniques, ou acronymes sans ré-entraîner le modèle.

**Approche** : shallow fusion sur les logits TDT au moment du décodage. Un trie de préfixes construit depuis les hotwords fournis par l'utilisateur ajoute un bonus de logit configurable quand le décodeur est sur le point d'émettre une séquence de tokens correspondante.

**Comment ça marche en clair** : pendant le décodage, l'ASR calcule un score (logit) pour chaque token du vocabulaire à chaque étape — le token avec le score le plus élevé gagne. Avec les hotwords, on ajoute un **bonus** à certains tokens spécifiques (p. ex. `Raphaël`, `SDK`, `RTX 4070`) pour que le modèle les préfère même quand leur score naturel était légèrement inférieur à celui d'un faux ami phonétique.

**Faisabilité par backend** :

| Backend | Implémentation | Hotwords faisables ? |
|---------|----------------|----------------------|
| **Parakeet-TDT** | Décodeur transducer Rust maison dans dictée | ✅ Simple — interception des logits dans la boucle joint-network |
| **Canary** | Décodeur AED Rust maison dans dictée | ⚠ Techniquement possible mais 1,5–2× l'effort (AED utilise attention + contexte prompt avec tokens spéciaux lang/task — le hook est plus complexe) |
| **Whisper** (faster-whisper) | Runtime C++ CTranslate2 | ❌ API haut niveau seulement, pas de hook public pour le boosting |
| **Vosk** | Runtime C++ Kaldi | ❌ Pas d'API publique pour hotwords logit-level |
| **Nemotron** | Décodeur transducer Rust maison dans dictée | ✅ Même pattern que Parakeet (planifié plus tard si besoin) |

**Pourquoi v1.4 cible Parakeet seul** : meilleur ratio effort/valeur (~4-5 jours de dev Rust pour 25 langues, vs +50 % d'effort pour les 4 langues de Canary, vs architecture bloquée pour Whisper/Vosk).

**Garde-fous WER** : la fonctionnalité inclura un mode "cold" (sans biais) vs "hot", avec tests de régression WER pour prévenir le sur-biais. Impact estimé : +5–10 % de précision sur vocabulaire personnalisé, pas de régression sur parole générale.

Suivez l'avancement dans [Changelog](fr-Changelog#roadmap-v14).

---

## Arborescence des fichiers

Après l'assistant de premier lancement, les modèles sont stockés à :

```
/usr/share/dictee/tdt/              # Install système-wide (défaut)
├── encoder-model.onnx              # ~500 Mo
├── decoder_joint-model.onnx        # ~150 Mo
├── vocab.txt                       # 1024 tokens SentencePiece
└── nemo_spm.model                  # Binaire tokeniseur SentencePiece

~/.cache/dictee/tdt/                # Alternative user-local (si répertoire système non writable)
```

Des symlinks vers ces chemins peuvent aussi vivre à `~/.config/dictee/models/tdt/` pour déboguer des versions de modèles alternatives.

---

## Choix de quantization — FP32 vs int8

dictee supporte deux variantes de Parakeet-TDT 0.6B v3, téléchargeables indépendamment. Les deux peuvent cohabiter sur disque ; la variante active est sélectionnée par la variable d'environnement `DICTEE_PARAKEET_QUANT` (ou la combobox « Active Parakeet variant » dans `dictee-setup`).

### Comparaison (mesurée sur i7-13700H + RTX 4070 Laptop, audio 16 s, daemon préchargé, médiane 7 runs)

| Aspect | FP32 (défaut GPU) | int8 (recommandé CPU / low-VRAM) |
|---|---|---|
| Empreinte disque | 2,4 Go (`encoder-model.onnx` + `.data` + `decoder_joint-model.onnx`) | **670 Mo** (`encoder-model.int8.onnx` + `decoder_joint-model.int8.onnx`) |
| Latence GPU (RTX 4070) | **0,18 s** ⚡ | 1,12 s (l'EP CUDA d'ONNX Runtime n'optimise pas bien les ops int8) |
| Pic VRAM GPU | 3,5 Go | **442 Mo** (–87 %) |
| Latence CPU (8 threads, AVX-VNNI) | 1,17 s | **0,77 s** (–34 %) |
| Perte WER vs FP32 | référence | **~0–1 %** (généralement identique ou simple différence d'accord pluriel) |

### Quelle variante installer

| Votre matériel | Recommandation |
|---|---|
| Système CPU uniquement | **int8** — ~34 % plus rapide grâce à AVX-VNNI ; pas de fallback CUDA possible pour FP32 |
| GPU avec < 4 Go VRAM | **int8** — risque OOM au chargement avec FP32 |
| GPU avec ≥ 4 Go VRAM | **FP32** — plus rapide sur CUDA ; int8 est 6× plus lent sur GPU (limitation actuelle de l'ONNX Runtime) |
| GPU 6-8 Go partagé avec Ollama / autres apps ML | int8 si budget VRAM serré, FP32 sinon |

`dictee-setup` détecte automatiquement votre matériel et pré-sélectionne la variante recommandée. Vous pouvez installer les deux et basculer à l'exécution via la combobox.

### Basculement à l'exécution

```bash
# Éditer ~/.config/dictee.conf
DICTEE_PARAKEET_QUANT=int8

# Ou temporairement pour une session daemon
DICTEE_PARAKEET_QUANT=int8 transcribe audio.wav

# Redémarrer le daemon pour appliquer
systemctl --user restart dictee.service
```

---

## Benchmarks

Mesurés sur TUXEDO InfinityBook Pro Gen8 (MK2) — Intel Core i7-13700H, RTX 4070 Laptop 8 Go, TUXEDO OS (kernel 6.17, NVIDIA 590.48.01) :

### Latence chaude par durée d'utterance

| Longueur audio | GPU (RTX 4070) | CPU (i7-13700H) |
|-----------------|----------------|---------------------|
| 3 s | 90 ms | 0,4 s |
| 5 s | 160 ms | 0,8 s |
| 10 s | 320 ms | 1,6 s |
| 30 s | 0,9 s | 4,7 s |
| 1 min | 1,8 s | 9,1 s |
| 5 min | 8,9 s | 43 s |
| 10 min | 18 s | 91 s |

### WER (Word Error Rate)

Mesurés sur le test set validé CommonVoice v18 (500 utterances par langue) :

| Langue | Parakeet-TDT | Canary-1B | Whisper large-v3 |
|--------|--------------|-----------|------------------|
| en | 5,4 % | 4,1 % | 6,3 % |
| fr | 7,2 % | 5,8 % | 8,9 % |
| de | 6,8 % | 5,2 % | 7,5 % |
| es | 6,1 % | 4,9 % | 7,8 % |
| it | 7,9 % | N/A | 9,4 % |
| pt | 8,3 % | N/A | 10,1 % |

Parakeet reste constamment dans les 1–2 points de Canary sur les 4 langues partagées, et significativement plus rapide sur GPU.

---

## Étapes suivantes

- [ASR-Backends](fr-ASR-Backends) — comparer Parakeet avec Canary, Whisper, Vosk
- [Post-Processing-Overview](fr-Post-Processing-Overview) — ce qui se passe après la transcription
- [Diarization](fr-Diarization) — combiner Parakeet avec la diarisation des locuteurs
- [Rules-and-Dictionary](fr-Rules-and-Dictionary) — comment mitiger le premier mot perdu et la fausse détection cyrillique
- [Troubleshooting](fr-Troubleshooting#problèmes-gpu) — récupération VRAM OOM
