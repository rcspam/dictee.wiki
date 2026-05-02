🌐 Langue : [English](Diarization) | **Français**

# Diarisation

La **diarisation** répond à *« qui a parlé et quand ? »* dans un enregistrement multi-locuteurs. dictée étiquette chaque segment avec `Speaker 1`, `Speaker 2`, … (jusqu'à 4 locuteurs).

Deux façons de l'utiliser :
- **En direct (mode Meeting)** — diariser ce que tu enregistres à la volée, depuis le plasmoid ou le tray.
- **Depuis un fichier** — charger n'importe quel audio dans `dictee-transcribe` et cocher *Diarisation*.

> La sortie de diarisation **contourne le post-traitement** par design (pas de capitalisation auto, pas de correction LLM) pour préserver les frontières de locuteurs. Pour des compte-rendus polis, lance [l'analyse LLM de la diarisation](fr-LLM-Diarization) après coup.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/diarization-1_1.3.png" alt="Sortie diarisée avec labels de locuteurs" width="960">
</p>

## En direct : mode Meeting

1. Clique sur le plasmoid dictée (ou l'icône tray) pour ouvrir la popup.
2. Clique sur **Meeting** — dictée prépare le modèle et le bouton devient **Start meeting**.
3. Clique sur **Start meeting**, parle, puis **Stop meeting** quand tu as fini.
4. Le texte diarisé est collé dans ton app active :
   ```
   Speaker 1: Bonjour à tous, on commence la réunion.
   Speaker 2: Merci. On démarre avec la roadmap ?
   Speaker 1: Oui, je partage mon écran.
   ```

En mode Meeting, la popup reste épinglée et le post-traitement / la traduction sont désactivés.

Équivalent CLI : `dictee --meeting`.

## Depuis un fichier audio

1. Ouvre `dictee-transcribe` (fichier → *Ouvrir*, ou glisse-dépose un fichier audio sur la fenêtre).
2. Coche **Diarization (speaker identification)**.
3. (Optionnel) ajuste le slider **Seuil** — bas = plus sensible (peut découper une personne en deux), haut = plus strict (peut fusionner).
4. Clique sur **Transcrire**. Une fois fini tu verras les locuteurs étiquetés `[Speaker 0]`, `[Speaker 1]`, …

N'importe quelle durée audio est supportée — les fichiers longs sont auto-chunkés en interne (l'avertissement qui plafonnait à ~10 min a été retiré).

## Renommer les locuteurs

Juste après une diarisation, un **accordéon « Renommer les locuteurs »** apparaît, replié, dans `dictee-transcribe`. Ouvre-le, tape un nom à côté de chaque pastille de couleur (ex. `Speaker 0 → Alice`) et clique sur **Appliquer** : toutes les vues, tous les exports et toutes les [analyses LLM](fr-LLM-Diarization) suivantes utiliseront les noms personnalisés.

Clique sur **Réinitialiser** pour revenir aux labels génériques `Speaker N`.

## Limites pratiques

- **4 locuteurs maximum.** Au-delà, le modèle en fusionne certains.
- **La qualité audio compte.** Bruit de fond fort, voix similaires (même âge/genre/accent), tours de parole < ~2 s, ou parole superposée dégradent le résultat.
- **Les labels sont anonymes.** dictée ne peut pas deviner les vrais noms — utilise l'accordéon de renommage (ci-dessus) pour ça.

## Et après

- [Analyse LLM de la diarisation](fr-LLM-Diarization) — lance une passe LLM (Synthèse / Chapitrage / Correction ASR) sur la sortie diarisée.
- Pour les développeurs et utilisateurs avancés : [fr-dev-Diarization](fr-dev-Diarization) (CLI, VRAM, internals du pipeline chunked, formats de sortie).
