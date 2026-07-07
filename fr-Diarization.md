🌐 Langue : [English](Diarization) | **Français**

# Diarisation

La **diarisation** répond à *« qui a parlé et quand ? »* dans un enregistrement multi-locuteurs. dictée étiquette chaque tour de parole avec `Speaker 0`, `Speaker 1`, … que tu peux ensuite renommer (Alice, Bob, …) en deux clics. Depuis la v1.4, la transcription de fichiers n'a **plus de limite de nombre de locuteurs** (voir [l'encart plus bas](#plus-de-4-locuteurs)) ; le mode Meeting en direct identifie jusqu'à 4 locuteurs.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-demo_1.3.gif" alt="Démo : diarisation d'un fichier audio dans dictee-transcribe" width="960">
</p>

Deux façons de l'utiliser :

- **En direct (mode Meeting)** — diariser ce que tu enregistres à la volée, depuis le plasmoid ou le tray.
- **Depuis un fichier** — charger n'importe quel audio dans `dictee-transcribe` et cocher *Diarisation*.

> La sortie diarisée **contourne le post-traitement** par design (pas de capitalisation auto, pas de correction LLM) pour préserver les frontières de locuteurs. Pour des compte-rendus polis, lance [l'analyse LLM de la diarisation](fr-LLM-Diarization) après coup.

## En direct : mode Meeting

1. Clique sur le **plasmoid dictée** (ou l'icône tray) pour ouvrir la popup.
2. Clique sur **Meeting** — dictée prépare le modèle, le bouton devient **Start meeting**.
3. Clique sur **Start meeting**, parle, puis **Stop meeting** quand tu as fini.
4. Le texte diarisé est collé dans ton app active :
   ```
   Speaker 1: Bonjour à tous, on commence la réunion.
   Speaker 2: Merci. On démarre avec la roadmap ?
   Speaker 1: Oui, je partage mon écran.
   ```

En mode Meeting, la popup reste épinglée et le post-traitement / la traduction sont automatiquement désactivés.

Équivalent CLI : `dictee --meeting`.

## Depuis un fichier audio

1. Ouvre `dictee-transcribe` (menu *Fichier → Ouvrir*, ou **glisse-dépose** un audio sur la fenêtre).
2. Coche **Diarisation (identification des locuteurs)**.
3. *(Optionnel)* ajuste le slider **Seuil** — voir l'encart ci-dessous pour comprendre.
4. Clique sur le gros bouton **violet « Transcrire »** à droite.

<a id="plus-de-4-locuteurs"></a>
> **💡 Plus de 4 locuteurs ? (v1.4)**
>
> Par défaut, dictée identifie jusqu'à 4 locuteurs. Pour aller au-delà,
> ouvre **dictee-setup**, va dans la section du backend *Parakeet* et
> installe le modèle **Diarisation multi-locuteurs** (un téléchargement
> d'environ 60 Mo). C'est tout : la transcription de fichiers l'utilise
> ensuite automatiquement — aucun réglage à changer — et il n'y a **plus
> aucune limite de nombre de locuteurs**. Il distingue aussi nettement
> mieux les voix, même à 2 ou 3 locuteurs : ça vaut le coup de
> l'installer dans tous les cas.

> **💡 Comprendre le slider Seuil**
>
> <p align="center"><img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-threshold_1.3.png" alt="Slider Threshold à 50%" width="313"></p>
>
> Le seuil règle la facilité avec laquelle dictée décide que deux voix
> sont deux personnes *différentes* :
>
> | Position | Comportement | Quand l'utiliser |
> |---|---|---|
> | **Bas** (0-40 %) | Sépare facilement → **plus de locuteurs** détectés. | Dialogues vifs, voix très distinctes. Au prix : une seule personne peut parfois être découpée en deux locuteurs si sa voix change un peu. |
> | **50 %** (défaut) | Équilibré. | **La plupart des cas.** Réunions normales, podcasts, interviews. |
> | **Haut** (60-100 %) | Plus strict → **moins de locuteurs** détectés. | Audio bruité, voix similaires (frères, collègues du même âge), ou si tu vois trop de Speaker N qui sont en réalité une seule personne. Risque inverse : deux personnes proches peuvent être fusionnées. |
>
> Si le résultat ne te plaît pas, change le slider et **relance** — un nouvel onglet est créé pour chaque essai (le titre indique la valeur, ex. `#2 Diarize 70%`), tu peux comparer côte à côte.

Pendant le travail (avec un spinner qui tourne dans le titre de l'onglet), tu peux ouvrir d'autres onglets ou changer de fenêtre — dictée te rendra la main toute seule. Si tu changes d'avis, **ferme l'onglet en cours** : la diarisation s'annule proprement et libère la GPU.

Une fois terminé, tu vois les locuteurs étiquetés à côté de chaque tour de parole, avec une **couleur dédiée par locuteur** (rouge, bleu, vert, orange) qu'on retrouve aussi sur la timeline du lecteur audio :

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-timeline_1.3.png" alt="Timeline diarisée : bandes colorées par locuteur + triangle rouge de position" width="960">
</p>

- Les **bandes colorées** sur la timeline montrent quel locuteur parle quand
- Le **triangle rouge** au-dessus de la timeline indique la position de lecture
- Clique sur les **boutons ⏮ / ⏭** (double flèche avec barre) à côté du lecteur pour sauter au segment précédent / suivant — pratique pour rejouer juste un tour de parole

### Synchroniser audio et texte

Trois toggles, juste sous l'en-tête de l'accordéon « Renommer les locuteurs », te permettent de **lier la lecture audio au texte affiché** dans les deux sens. Tous les trois sont mémorisés entre les sessions.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-sync_1.3.png" alt="Toggles de synchronisation audio/texte sous l'accordéon Rename speakers" width="960">
</p>

| Toggle | Ce qu'il fait | Quand l'activer |
|---|---|---|
| **Suivre la lecture dans le texte** | Le curseur de texte se déplace en temps réel pendant que l'audio joue. Tu vois exactement *où* tu es à mesure que ça parle. | Pour relire à voix lente : tu écoutes, ton œil suit. |
| **Lecture auto au clic dans le texte** | Cliquer sur n'importe quel segment du texte saute la lecture audio à l'instant correspondant. | Pour vérifier rapidement *« ai-je bien dit ça ? »* — un clic sur la phrase, l'audio joue. |
| **Surligner le segment courant** | Le segment dont l'audio est en train de jouer est souligné dans le texte. | Pour ne jamais perdre le fil sur un audio long et dense — l'œil retrouve sa place en un coup d'œil. |

Tu peux les activer indépendamment ou tous ensemble — le combo *« Suivre + Surligner »* est particulièrement utile pour relire un compte-rendu de réunion en passant en revue chaque tour de parole.

> 💡 **Durée audio** : aucune limite. Les fichiers longs (1 h, 2 h, davantage) sont **découpés automatiquement** en interne. Tu vois la progression chunk par chunk dans le statut.

## Renommer les locuteurs

Juste après la diarisation, un accordéon **« Renommer les locuteurs »** apparaît, replié, sous les sections Transcribe / Translate. Ouvre-le, tape un vrai nom à côté de chaque pastille de couleur (`Speaker 0 → Alice`) et clique sur **Apply** : *toutes* les vues (texte, timeline, exports) et *toutes* les futures [analyses LLM](fr-LLM-Diarization) utiliseront les noms personnalisés. **Reset** revient aux labels génériques `Speaker N`.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-rename_1.3.png" alt="Accordéon Rename speakers : champs de saisie + Apply / Reset" width="960">
</p>

## Exporter

Le bouton **Export…** (en bas) propose :

- **Texte brut** (`.txt`) — un export simple `Speaker: ligne` ;
- **SRT** (`.srt`) — sous-titres avec timestamps, prêts pour ta vidéo ;
- **JSON** (`.json`) — segments complets avec `start`, `end`, `speaker`, `text` (idéal pour scripts).

Le dialog exporte **l'onglet actif** — son nom est affiché en haut (`Tab : …`). Coche un ou plusieurs formats, modifie le préfixe de nom de fichier si tu veux, choisis le dossier de sortie et clique sur **Export**. Pour exporter un autre onglet (transcription brute, synthèse LLM, etc.), bascule dessus dans la fenêtre principale puis ré-ouvre **Export…**.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/export-tab.png" alt="Dialog Export : onglet actif, format(s), préfixe de nom, dossier" width="520">
</p>

Les noms personnalisés via l'accordéon de renommage sont propagés à tous les formats d'export.

## Aller plus loin avec un LLM

Une fois la diarisation prête (ou la transcription brute si tu n'as pas coché Diarisation), le bouton **LLM analysis…** s'active sous l'onglet actif. Clique dessus pour ouvrir le dialog :

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/llm-analysis.png" alt="Dialog LLM analysis : choix du profil, du provider et du modèle" width="720">
</p>

Tu y choisis trois choses :

- **Profile** — Synthèse / compte-rendu, Chapitrage, Correction ASR contextuelle (built-ins) ou un de tes profils. La liste est filtrée selon le tab : un onglet diarisé ne propose que les profils diarisés ; un onglet brut, que les profils plain text. Édite tes profils via *dictee-setup → LLM Diarization → Manage profiles…*
- **Provider** — le serveur LLM à interroger (Ollama, OpenAI, Claude, Gemini, Mistral, DeepSeek, Cerebras, OpenRouter, LM Studio, Jan, vLLM…). Configurés via *Manage providers…*
- **Model** — pré-rempli avec le `default_model` du profil ; tu peux le surcharger pour ce run uniquement (ex. tester `gpt-oss:120b-cloud` à la place de `gemma3:4b`).

Le résultat tombe dans un **nouvel onglet** `LLM: <profil> · <model>` à côté de la transcription, **en streaming** (tu vois le texte apparaître au fur et à mesure). Le tab original n'est jamais modifié. La sortie est dans **ta langue native** (`DICTEE_LANG_SOURCE`), peu importe la langue de l'audio.

> **Annuler en cours de génération** : ferme simplement l'onglet `LLM: …` — la requête HTTP est abortée immédiatement (utile pour libérer la VRAM ou stopper un Ollama qui réfléchit trop longtemps).

### Exporter le résultat LLM

Sur un onglet LLM, le bouton **Export…** ouvre un dialog dédié (différent de l'export texte/SRT/JSON de la transcription) :

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/export-llm.png" alt="Dialog d'export LLM : Markdown ou PDF" width="520">
</p>

Deux formats :

- **Markdown** (`.md`) — le LLM produit déjà du Markdown, le fichier est écrit tel quel (idéal pour Obsidian, Joplin, Logseq, GitHub…) ;
- **PDF** (`.pdf`) — rendu via Qt à partir du Markdown : titres, listes, gras, tableaux propres pour partager ou archiver.

Tu peux cocher les deux pour générer les deux fichiers en un clic. Nom de fichier et dossier éditables.

Détails complets (édition des prompts, options par profil, tableau context-window par backend, désactivation du thinking) sur la page [Analyse LLM de la diarisation](fr-LLM-Diarization).

## Limites pratiques

- **Mode Meeting en direct : 4 locuteurs max.** L'aperçu en direct repose sur le modèle streaming, plafonné à 4. Au-delà, il en fusionne certains.
- **Transcription de fichiers : aucune limite de locuteurs** une fois le [modèle Diarisation multi-locuteurs](#plus-de-4-locuteurs) installé (v1.4). Sans lui, la limite de 4 s'applique là aussi.
- **La qualité audio compte.** Bruit de fond fort, voix proches (même âge/genre/accent), tours < ~2 s, ou parole superposée dégradent le résultat.
- **Les labels sont anonymes.** dictée ne devine pas les vrais noms — utilise l'accordéon de renommage.

## Et après

- [Analyse LLM de la diarisation](fr-LLM-Diarization) — Synthèse / Chapitrage / Correction ASR avec ton LLM préféré.
- Pour les développeurs / utilisateurs avancés : [fr-dev-Diarization](fr-dev-Diarization) (CLI, VRAM, internals du pipeline chunked, formats de sortie bruts).
