🌐 Langue : [English](Post-Processing-Overview) | **Français**

# Vue d'ensemble du post-traitement

La sortie ASR brute est rarement parfaite. dictée exécute un **pipeline configurable en 12 étapes** pour corriger les erreurs de reconnaissance courantes, appliquer les règles utilisateur, convertir les nombres et dates, invoquer optionnellement un LLM pour un polissage de fluidité, et finalement coller le résultat dans l'application active.

Chaque étape est configurable via l'onglet **Post-traitement** de l'[assistant de configuration](fr-Installation), et peut être testée en direct via le **panneau de test** intégré sans lancer de dictée réelle. Cette page donne une vue à vol d'oiseau ; des pages dédiées couvrent chaque sous-système majeur ([Rules-and-Dictionary](fr-Rules-and-Dictionary), [LLM-Correction](fr-LLM-Correction), [Numbers-Dates-Continuation](fr-Numbers-Dates-Continuation)).

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp.png" alt="Onglet Post-traitement avec sidebar de navigation" width="720">
</p>

## Table des matières
- [Diagramme du pipeline](#diagramme-du-pipeline)
- [12 étapes en détail](#12-étapes-en-détail)
- [Panneau de test en direct](#panneau-de-test-en-direct)
- [Activer / désactiver les étapes](#activer--désactiver-les-étapes)
- [Jeux de règles par langue](#jeux-de-règles-par-langue)
- [Bypass diarisation](#bypass-diarisation)
- [Où tourne le post-traitement](#où-tourne-le-post-traitement)
- [Budget performance](#budget-performance)

---

## Diagramme du pipeline

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/icons/microphone-symbolic-dark.svg" alt="micro" width="48" title="Entrée microphone">
  &nbsp;→&nbsp;
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/icons/asr-symbolic-dark.svg" alt="ASR" width="48" title="Transcription ASR">
  &nbsp;→&nbsp;
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/icons/translate-symbolic-orange-dark.svg" alt="traduction (optionnelle)" width="48" title="Traduction (optionnelle)">
  &nbsp;→&nbsp;
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/icons/workspacelistentryicon-pencilandpaper-symbolic-dark.svg" alt="texte final" width="48" title="Texte final saisi dans l'application active">
</p>

Signification : 🎙 **micro** (entrée audio) → **ASR** (transcription) → 🔤 **traduction** *optionnelle* → ✏️ **texte final** saisi dans l'application active. Les étapes de post-traitement (détaillées plus bas) s'intercalent entre l'ASR et le texte final. C'est exactement le même jeu d'icônes que la visualisation en haut de l'onglet Post-traitement dans `dictee-setup`.

```
┌─────────────────────────────────┐
│ Sortie ASR (texte brut + lang)  │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 1. Normalisation variantes ASR  │
│ 2. Substitution dictionnaire    │
│ 3. Conversion nombres & dates   │
│ 4. Fusion tampon continuation   │
└──────────────┬──────────────────┘
               ↓
┌─────────────────────────────────┐
│ 5. Règles regex (pré-LLM)       │
└──────────────┬──────────────────┘
               ↓
         ┌─────┴─────┐
         │ LLM on ?  │
         └──┬──────┬─┘
           oui    non
            ↓      ↓
┌──────────────────────────┐
│ 6. Correction LLM        │
│    (Ollama, pos first)   │
└──────────────┬───────────┘
               ↓
┌─────────────────────────────────┐
│ 7. Règles regex (post-LLM)      │
│ 8. Short-text keepcaps          │
│ 9. Mode correspondance étendu   │
│ 10. Capitalisation finale       │
└──────────────┬──────────────────┘
               ↓
         ┌─────┴─────┐
         │ Traduire ?│
         └──┬──────┬─┘
           oui    non
            ↓      ↓
┌──────────────────────────┐
│ 11. Traduction           │
│     (backend choisi)     │
└──────────────┬───────────┘
               ↓
┌─────────────────────────────────┐
│ 12. Coller / injecter (dotool)  │
└─────────────────────────────────┘
```

---

## 12 étapes en détail

### 1. Normalisation variantes ASR

**Quoi** : mappe différentes variantes textuelles du même mot produites par différents backends ASR vers une forme canonique. Exemple : `(?i)\b(cant|can not|can't)\b → can't`.

**Pourquoi** : les règles pattern-based et les lookups du dictionnaire en aval attendent une forme canonique unique. Sans cette étape, vous auriez besoin de N variantes par règle.

**Config** : section `[variants]` de `rules.conf`. 7 langues × ~50 règles chacune livrées par défaut.

### 2. Substitution dictionnaire

**Quoi** : substitutions littérales mot-pour-mot (mots mal reconnus, noms propres, vocabulaire technique).

**Pourquoi** : les modèles ASR se trompent sur les termes spécifiques au domaine (noms de vos collègues, noms de code produits, acronymes comme GPT/SDK/API).

**Config** : `dictionary.conf`. Voir [Rules-and-Dictionary](fr-Rules-and-Dictionary#syntaxe-dictionnaire).

### 3. Conversion nombres & dates

**Quoi** : nombres parlés → chiffres. `"vingt-trois"` → `"23"`, `"one point three"` → `"1.3"`, `"quatorze heures trente"` → `"14 h 30"`.

**Pourquoi** : la plupart des apps attendent des chiffres dans les champs. La conversion texte→nombre est aware de la langue (français utilise virgule pour décimales, anglais utilise point).

**Config** : toggle via wizard. Implémentation dans `dictee-postprocess` (Python, utilise `text2num`).

**Détails** : [Numbers-Dates-Continuation](fr-Numbers-Dates-Continuation).

### 4. Fusion tampon continuation

**Quoi** : si la dictée commence par le **mot déclencheur de continuation** (français `minuscule`, anglais `continue`, etc.), fusionne avec le tampon de dernier-mot de la dictée précédente.

**Pourquoi** : les modèles ASR ne voient pas le contexte entre enregistrements séparés. La continuation vous permet de faire une pause en milieu de phrase et de reprendre naturellement.

**Config** : mot déclencheur par langue dans `rules.conf`. Tampon persisté dans `/dev/shm/.dictee_continuation`.

**Détails** : [Numbers-Dates-Continuation#tampon-de-continuation](fr-Numbers-Dates-Continuation#tampon-de-continuation).

### 5. Règles regex (pré-LLM)

**Quoi** : patterns regex Python définis par l'utilisateur appliqués avant la correction LLM.

**Pourquoi** : transformations déterministes que vous ne voulez pas que le LLM touche (commandes vocales comme "à la ligne" → `\n`, "virgule" → `,`).

**Config** : section `[rules_pre]` de `rules.conf`. Voir [Rules-and-Dictionary#syntaxe-règles](fr-Rules-and-Dictionary#syntaxe-règles).

### 6. Correction LLM (optionnel)

**Quoi** : Ollama polit l'orthographe, la ponctuation, la grammaire et la fluidité sans changer le sens.

**Pourquoi** : attrape des erreurs que les règles regex ne peuvent pas exprimer (accord sujet-verbe, accents manquants en français, etc.).

**Position** : configurable — first (avant règles post-LLM), last (après tout), ou hybrid (les deux).

**Config** : toggle wizard + sélecteur de position. Voir [LLM-Correction](fr-LLM-Correction).

### 7. Règles regex (post-LLM)

**Quoi** : identique à l'étape 5 mais tourne **après** le LLM (ou juste après l'étape 5 si le LLM est off).

**Pourquoi** : règles qui entreraient en conflit avec la sortie LLM (p. ex. forcer une capitalisation spécifique que le LLM annulerait).

### 8. Short-text keepcaps (nouveau en v1.3)

**Quoi** : préserve la capitalisation définie par l'utilisateur sur les utterances courtes (< 4 mots). Empêche la mise en minuscules automatique de dictées comme "GPT-4" ou "SDK" que la capitalisation finale normaliserait sinon.

**Pourquoi** : liste d'exceptions par langue pour acronymes, noms de produits, identifiants de code.

**Config** : dialogue "Exceptions keepcaps" wizard par langue.

### 9. Mode correspondance étendu (nouveau en v1.3)

**Quoi** : toggle pour appliquer la logique keepcaps au-delà du seuil des 4 mots short-text.

**Pourquoi** : pour les dictées chargées de code où préserver les identifiants importe toujours.

**Config** : toggle wizard.

### 10. Capitalisation finale

**Quoi** : capitalise la première lettre de la sortie. Optionnel : capitalise après `.` `!` `?` de fin de phrase.

**Pourquoi** : Parakeet-TDT produit la capitalisation native, mais les autres backends (Vosk surtout) ne le font pas. Cette étape normalise.

**Config** : toggle wizard.

### 11. Traduction (optionnelle)

**Quoi** : si `--translate` a été utilisé, envoie le texte entièrement post-traité au [backend de traduction](fr-Translation) choisi et remplace la sortie par la traduction.

**Pourquoi** : après post-traitement, le texte est plus propre → la qualité de traduction est meilleure.

**Config** : flag `dictee --translate` + choix du backend de traduction.

### 12. Coller / injecter

**Quoi** : simule l'entrée clavier via `dotool` pour taper le texte final dans l'application active.

**Pourquoi** : fonctionne avec **n'importe quelle** application, n'importe quel WM, n'importe quel champ de saisie — pas besoin de copier/coller via presse-papiers (bien que le paste clipboard soit une route alternative).

**Config** : réglage "Méthode de collage" du wizard. Défaut : `dotool type`.

---

## Démo animée du pipeline

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/postprocess.gif" alt="Pipeline post-traitement en action" width="900">
</p>

## Panneau de test en direct

L'onglet Post-traitement de l'assistant de configuration inclut un **panneau de test** où vous pouvez :

1. Coller n'importe quel texte ASR brut
2. Voir comment il se transforme à chacune des 12 étapes
3. Surligner la règle qui a matché (index de règle cliquable)
4. Tweaker les règles et voir l'effet instantanément (pas de dictée nécessaire)

Le panneau supporte **3 modes** :
- **Texte unique** : tapez une ligne, voir la sortie
- **Live config** : éditez des règles dans un onglet, voyez l'effet dans un autre
- **Fichier WAV** : chargez un vrai fichier audio, voyez le pipeline complet (ASR → post-traitement → sortie)

Captures d'écran dans le [README du projet](https://github.com/rcspam/dictee/blob/master/README.fr.md#post-traitement).

---

## Activer / désactiver les étapes

Les 12 étapes sont individuellement basculables depuis l'assistant de configuration. Cas utiles :

- **Mode diarisation** : le pipeline est entièrement contourné (voir ci-dessous)
- **Déboguer une étape spécifique** : désactivez tout le reste pour isoler
- **Mode faible latence** : désactivez la correction LLM (économise 2–3 s sur chaque dictée)

L'état runtime est stocké dans `~/.config/dictee/dictee.conf`. Chaque étape a une variable d'env `DICTEE_PP_*` correspondante que vous pouvez override pour tester :

```bash
DICTEE_PP_LLM=0 dictee   # dictée one-shot sans LLM
```

---

## Jeux de règles par langue

Les règles et le dictionnaire sont séparés par langue :

```
/usr/share/dictee/rules/
├── rules-en.conf
├── rules-fr.conf        # install par défaut inclut un ensemble curé
├── rules-de.conf
├── rules-es.conf
├── rules-it.conf
├── rules-pt.conf
└── rules-uk.conf
```

Les personnalisations utilisateur vivent dans :

```
~/.config/dictee/
├── rules.conf           # overrides (fusionnés au-dessus des règles système)
└── dictionary.conf
```

Voir [Rules-and-Dictionary](fr-Rules-and-Dictionary).

---

## Bypass diarisation

Quand la [diarisation](fr-Diarization) est activée (mode Meeting), le **pipeline en 12 étapes est entièrement contourné par design** :

- Les labels de locuteurs (`Speaker 1 :`, `Speaker 2 :`) doivent être préservés tels quels
- Les frontières inter-locuteurs seraient cassées par les règles regex ou le reflow LLM
- La traduction d'une transcription multi-locuteurs produit une sortie incohérente

Seul un formatage minimal est appliqué (nettoyage d'espaces, préfixe de locuteur). Pour une transcription de réunion nécessitant des corrections, faites-la passer dans le panneau de test manuellement après coup.

---

## Où tourne le post-traitement

Le pipeline est implémenté dans `pkg/dictee/usr/bin/dictee-postprocess` (Python, indépendant de PyQt6). Il est invoqué par :

- Le script shell principal `dictee` (étape 3 de `main()`)
- Le panneau de test de `dictee-setup`
- CLI directe : `echo "texte brut" | dictee-postprocess --lang fr --llm-position first`

L'exécution du pipeline est séquentielle, pas parallèle. Les 12 étapes tournent en ~50–80 ms sans LLM, 2–3 s avec LLM.

---

## Budget performance

Répartition typique de latence pour une dictée française de 5 secondes avec post-traitement complet + LLM + traduction :

| Étape | Temps |
|-------|-------|
| 1–4. Variantes + dict + nombres + continuation | ~15 ms |
| 5. Règles regex (pré-LLM) | ~5 ms |
| 6. Correction LLM (Ollama Gemma 3 4B, GPU) | ~2,5 s |
| 7. Règles regex (post-LLM) | ~5 ms |
| 8. Short-text keepcaps | ~2 ms |
| 9. Correspondance étendue | ~5 ms |
| 10. Capitalisation finale | ~1 ms |
| 11. Traduction (Google) | ~0,5 s |
| 12. Collage via dotool | ~50 ms |
| **Total post-traitement** | **~3,1 s** |

Sans LLM + traduction : **~80 ms**. Le LLM est de loin l'étape la plus coûteuse.

---

## Étapes suivantes

- [Rules-and-Dictionary](fr-Rules-and-Dictionary) — syntaxe regex, dictionnaire, variantes, 7 langues
- [LLM-Correction](fr-LLM-Correction) — tuning position first/last/hybrid
- [Numbers-Dates-Continuation](fr-Numbers-Dates-Continuation) — conversion nombres, tampon continuation, mots déclencheurs
- [Translation](fr-Translation) — backends de traduction comparés
- [Diarization](fr-Diarization) — pourquoi le post-traitement est contourné en mode réunion
