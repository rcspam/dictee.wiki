🌐 Langue : [English](Diarization) | **Français**

# Diarisation

La **diarisation** est la tâche qui répond à *« qui a parlé et quand ? »* dans un enregistrement multi-locuteurs. dictée utilise le modèle **Sortformer** de NVIDIA (ONNX) pour segmenter l'audio en jusqu'à **4 locuteurs** et attacher des labels (`Speaker 1`, `Speaker 2`, …) à la sortie de transcription.

La diarisation est idéale pour les **comptes rendus de réunion**, les **interviews** et les **podcasts**. Elle est activée via le toggle **Mode Meeting** du plasmoid/tray, ou avec `dictee --meeting`. Contrairement à la dictée temps-réel, la sortie de diarisation **contourne entièrement le [pipeline de post-traitement](fr-Post-Processing-Overview)** par design — les frontières de locuteurs sont préservées verbatim.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-1_1.3.png" alt="Sortie diarisation avec labels de locuteurs" width="960">
</p>

## Table des matières
- [Comment fonctionne Sortformer](#comment-fonctionne-sortformer)
- [Jusqu'à 4 locuteurs](#jusquà-4-locuteurs)
- [VRAM & limites durée](#vram--limites-durée)
  - [Mode streaming (natif)](#mode-streaming)
  - [Mode transcription combinée](#mode-transcription-combinée)
  - [Mode batch chunked (auto pour audios longs)](#mode-batch-chunked)
- [Mode Meeting (UI)](#mode-meeting-ui)
- [Binaires CLI](#binaires-cli)
- [Format de sortie](#format-de-sortie)
- [Fusion des locuteurs entre chunks](#fusion-des-locuteurs-entre-chunks)
- [Pourquoi le post-traitement est contourné](#pourquoi-le-post-traitement-est-contourné)
- [Limitations](#limitations)

---

## Comment fonctionne Sortformer

**Sortformer** est le modèle de diarisation neuronale end-to-end de NVIDIA. Contrairement aux pipelines de diarisation traditionnels (VAD + embedding x-vector + clustering), Sortformer est un transformer unique qui prend l'audio brut et émet des poids d'attention par locuteur frame par frame.

**Propriétés clés :**

- **Streaming-natif** : traite des chunks de 10 secondes en interne avec overlap
- **Nombre de locuteurs fixe** : entraîné pour **jusqu'à 4 locuteurs** (des extensions pour plus existent mais ne sont pas packagées ici)
- **Pas d'enrollment des locuteurs** : les labels sont anonymes (`Speaker 1`, pas "Alice")
- **Agnostique à la langue** : la qualité de diarisation dépend de la présence de parole, pas du contenu

L'implémentation Rust de dictée (dans `src/sortformer.rs`) exécute le modèle via ONNX Runtime avec backend CUDA optionnel. Le fallback CPU fonctionne mais est 5–10× plus lent que le GPU.

---

## Jusqu'à 4 locuteurs

Sortformer plafonne strictement à 4 locuteurs. En pratique :

| Locuteurs réellement présents | Qualité |
|--------------------------------|---------|
| 1 | Trivial — toujours `Speaker 1` |
| 2 | Excellent — meilleur cas d'usage |
| 3 | Très bon — confusion mineure sur les interjections courtes |
| 4 | Bon — mislabeling occasionnel |
| 5+ | Certains locuteurs fusionnés — modèle forcé à tenir dans 4 labels |

Pour > 4 locuteurs (grands panels, conférences), découpez l'enregistrement par segments temporels ou utilisez un outil de diarisation dédié comme `pyannote.audio` en externe.

---

## VRAM & limites durée

La situation VRAM dépend du pipeline utilisé :

### Mode streaming

**Sortformer seul** (`transcribe-stream-diarize`, EN seul via Nemotron) streame nativement en chunks de 10 secondes :

| Durée audio | Pic VRAM |
|-------------|----------|
| 1 min | ~1,2 Go |
| 10 min | ~1,2 Go |
| 1 heure | ~1,2 Go |
| 10 heures | ~1,2 Go |

**Pas de limite de durée effective.** La mémoire est bornée par la taille du chunk.

### Mode transcription combinée

**Sortformer + Parakeet** (`transcribe-diarize`) est borné par le **chargement mel complet de Parakeet** :

| Durée audio | VRAM Parakeet | VRAM combinée |
|-------------|---------------|---------------|
| 5 min | ~2,2 Go | ~3,4 Go |
| 10 min | ~3,1 Go | ~4,3 Go |
| **15 min** | **~4,0 Go** | **~5,2 Go** (près du plafond 8 Go) |
| 20 min | ~5,0 Go | ~6,2 Go |
| 30 min | ~6,8 Go | ~8,0 Go ❌ OOM sur GPU 8 Go |

**Plafond pratique sur GPU 8 Go : ~10–15 minutes.** Au-delà, OOM ONNX sur `/pre_encode/conv/conv.0/Conv`.

Voir [Parakeet-TDT-Deep-Dive#utilisation-vram--limites-durée](fr-Parakeet-TDT-Deep-Dive#utilisation-vram--limites-durée) pour les chiffres Parakeet bruts.

### Mode batch chunked

Livré en v1.3 sous le binaire `transcribe-diarize-batch` — et **l'UI Transcribe bascule dessus automatiquement** quand l'audio dépasse 10 min + diarisation cochée + variante CUDA détectée. Le tooltip diarize indique « Fonctionne sur n'importe quelle durée grâce au pipeline auto-chunking ». Le pipeline :

1. Exécute Sortformer **une fois** sur l'audio complet (streaming, pas de plafond durée)
2. Découpe l'audio en segments chevauchants de 10 minutes via `ffmpeg`
3. Transcrit chaque chunk avec Parakeet-TDT en séquence (`transcribe-diarize-batch --no-diarize`)
4. Fusionne les labels de locuteurs entre chunks via les timestamps globaux Sortformer (argmax overlap)

**Validation terrain :**
- Keynote 29 min sur 8 Go CUDA → **04:56** (run RC3 sur audio utilisateur réel)
- Keynote 54 min, 3 locuteurs → **122 s** sur RTX 4070 (8 Go) — précision labeling locuteurs 94 % vs ground truth
- Pas d'OOM, pas de perte d'info pour les enregistrements ≥ 1 heure

**Edge cases (non bloquants, pour info) :**
- VRAM 4 Go ou 8 Go avec Ollama déjà chargé → Parakeet OOM. Pas de garde VRAM minimum implémentée.
- Un token tombant dans un trou de silence entre deux segments globaux Sortformer peut être tagué `UNKNOWN: <texte>`. Fallback prévisible, pas critique.

---

## Mode Meeting (UI)

```mermaid
flowchart TB
    A["🎙 Audio (N locuteurs)"] --> B["Sortformer<br/>(streaming, chunks 10s)"]
    B --> C1["Timestamps Speaker 1"]
    B --> C2["Timestamps Speaker 2"]
    B --> C3["Timestamps Speaker 3"]
    B --> C4["Timestamps Speaker 4"]
    C1 --> D["Parakeet-TDT<br/>(transcription)"]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E["Fusion par timestamps"]
    E --> F["Speaker 1 : texte<br/>Speaker 2 : texte<br/>Speaker 3 : texte"]
```

La façon la plus simple de déclencher la diarisation est le toggle **Meeting** dans le plasmoid ou le tray :

1. Ouvrez le popup du plasmoid ou le menu clic droit du tray
2. Basculez **« Mode Meeting »** ON
3. Démarrez la dictée normalement — l'audio est diarisé automatiquement
4. La sortie est collée avec les labels de locuteurs :

   ```
   Speaker 1 : Bienvenue à la réunion d'aujourd'hui.
   Speaker 2 : Merci. On commence par la roadmap ?
   Speaker 1 : Oui, allons-y. Je partage mon écran.
   ```

Le mode Meeting est **mutuellement exclusif** avec la dictée régulière : quand activé, le post-traitement standard et la traduction sont contournés.

### Équivalent CLI

```bash
dictee --meeting
```

---

## Binaires CLI

Trois binaires de diarisation sont livrés (du workspace Rust) :

| Binaire | But | Backend ASR | Streaming | Durée max |
|---------|-----|-------------|-----------|-----------|
| `transcribe-diarize` | Mode fichier, Sortformer + Parakeet | Parakeet-TDT | ❌ | ~15 min (8 Go) — l'UI bascule auto vers `-batch` au-delà |
| `transcribe-stream-diarize` | Mode fichier, Sortformer + Nemotron | Nemotron (EN seul) | ✅ | Pas de limite |
| `transcribe-diarize-batch` | Mode fichier, pipeline chunked | Parakeet-TDT | ⚠ Chunked | Pas de limite |

**Exemple :**

```bash
# Diarisation rapide d'un enregistrement de réunion
transcribe-diarize meeting.wav --sortformer-model /usr/share/dictee/sortformer/ \
  --parakeet-model /usr/share/dictee/tdt/ --lang fr
```

La sortie est écrite sur stdout avec les labels de locuteurs.

---

## Format de sortie

La sortie de diarisation de dictée est **du texte brut avec lignes de préfixe de locuteur** :

```
Speaker 1 : Bienvenue à la revue du deuxième trimestre.
Speaker 2 : Merci. On plonge dans les chiffres ?
Speaker 1 : Oui, j'ai le deck prêt.
Speaker 3 : Question rapide avant de commencer — l'appel est enregistré ?
Speaker 1 : Oui, pour compte-rendu interne uniquement.
```

Chaque changement de locuteur obtient une nouvelle ligne avec le préfixe `SpeakerN :`. Le label `Speaker N` est arbitraire — Sortformer ne peut pas inférer de noms.

**Formats de sortie optionnels** (via flags CLI) :

- `--format=rttm` — format diarisation standard (IDs locuteur frame-level)
- `--format=json` — JSON avec timestamps, IDs locuteur, scores de confiance
- `--format=srt` — format sous-titre avec timestamps

Le texte brut par défaut est ce qui est collé par `dictee --meeting`.

---

## Fusion des locuteurs entre chunks

Quand on utilise `transcribe-diarize-batch` (chunked), les labels de locuteurs des chunks séparés doivent être **fusionnés en un labeling global cohérent**.

**Algorithme :**

1. Exécuter Sortformer une fois sur l'**audio complet** pour obtenir les timestamps globaux des locuteurs
2. Découper l'audio en segments de 10 minutes avec overlap de 10 secondes
3. Transcrire chaque chunk avec Parakeet-TDT (produit des timestamps token-level)
4. Pour chaque mot transcrit, chercher son locuteur global via la sortie Sortformer
5. Émettre le résultat avec des labels `Speaker N` cohérents

Les fenêtres d'overlap servent à vérifier que la fusion est seamless : les mots près de la frontière des deux côtés doivent s'accorder sur le locuteur.

Détails de fusion dans `src/bin/transcribe_diarize_batch.rs`.

---

## Pourquoi le post-traitement est contourné

Quand le mode Meeting est ON, le [pipeline de post-traitement en 12 étapes](fr-Post-Processing-Overview) est **complètement sauté**. C'est un choix de design délibéré :

| Étape | Pourquoi ça casserait la diarisation |
|-------|--------------------------------------|
| 5/7. Règles regex | Les commandes vocales (`point`, `virgule`) pourraient être insérées dans le tour de parole du mauvais locuteur |
| 6. Correction LLM | Les LLM ne préservent pas les frontières de locuteurs — ils reflowent le texte librement |
| 8/9. Keepcaps | La gestion des acronymes est par-phrase, pas par-locuteur |
| 10. Capitalisation | La capitalisation de début de phrase entre en conflit avec la capitalisation de début de tour |
| 11. Traduction | La traduction de transcriptions multi-locuteurs est rarement cohérente |

Le seul formatage appliqué à la sortie diarisation est :
- Nettoyage des espaces (écraser les multi-espaces)
- Insertion du préfixe locuteur
- `\n` final après chaque tour

Si vous voulez un compte-rendu de réunion poli par LLM, faites tourner la sortie brute de diarisation à travers `dictee-postprocess` manuellement après coup.

---

## Limitations

### Nombre de locuteurs plafonné à 4

Aucune configuration runtime pour utiliser 5+ locuteurs. Nécessiterait un re-training / poids de modèle différents.

### Nommage anonyme des locuteurs

Les labels sont `Speaker 1`, `Speaker 2`, etc. Si vous voulez "Alice a dit…" / "Bob a dit…", lancez une passe de nommage séparée en matchant les embeddings voix contre des échantillons voix connues (non fourni par dictée).

### Qualité dépend de la qualité audio

Sortformer peine avec :
- Bruit de fond lourd
- Locuteurs aux voix similaires (même genre + âge + accent)
- Tours de parole très courts (< 2 s)
- Parole qui se chevauche (cross-talk)

### Fallback CUDA sur CPU silencieux

Si l'init CUDA échoue, `transcribe-diarize-batch` bascule silencieusement sur CPU (code à `diarize_only.rs:122-128`). L'inférence marche toujours mais 5–10× plus lente.

---

## Étapes suivantes

- [Parakeet-TDT-Deep-Dive#utilisation-vram--limites-durée](fr-Parakeet-TDT-Deep-Dive#utilisation-vram--limites-durée) — contexte VRAM
- [Post-Processing-Overview#bypass-diarisation](fr-Post-Processing-Overview#bypass-diarisation) — pourquoi le PP est sauté
- [CLI-Reference#transcribe-diarize](fr-CLI-Reference) — flags ligne de commande
- [Troubleshooting](fr-Troubleshooting) — problèmes spécifiques diarisation
