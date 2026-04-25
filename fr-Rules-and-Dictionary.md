🌐 Langue : [English](Rules-and-Dictionary) | **Français**

# Règles et Dictionnaire

Les **règles** et le **dictionnaire** sont des fichiers de données éditables par l'utilisateur qui alimentent quatre des 12 étapes de post-traitement. Les règles utilisent des regex Python pour des transformations pattern-based (frontières de mots, suffixes, variantes ASR, commandes vocales). Le dictionnaire gère les substitutions littérales (mots mal reconnus, noms propres, vocabulaire technique).

Les deux sont livrés avec des valeurs par défaut curées pour **7 langues** (anglais, français, allemand, espagnol, italien, portugais, ukrainien) et peuvent être personnalisés via l'onglet **Règles** de l'[assistant de configuration](fr-Installation). Les éditions utilisateur persistent dans `~/.config/dictee/rules.conf` et `~/.config/dictee/dictionary.conf`.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-pp-regex.png" alt="Éditeur de règles — visualisation pipeline + règles + panneau de test" width="960">
</p>

## Table des matières
- [Emplacements des fichiers](#emplacements-des-fichiers)
- [Syntaxe règles](#syntaxe-règles)
- [Catégories de règles](#catégories-de-règles)
- [Syntaxe dictionnaire](#syntaxe-dictionnaire)
- [Jeux de règles par langue (7 langues)](#jeux-de-règles-par-langue)
- [Commandes vocales (ponctuation + retours ligne)](#commandes-vocales)
- [Tester les règles en direct](#tester-les-règles-en-direct)
- [Protection ReDoS](#protection-redos)
- [Import / export](#import--export)
- [Variantes ASR](#variantes-asr)

---

## Emplacements des fichiers

```
/usr/share/dictee/                        # défauts système
├── rules.conf.default                    # ~500 lignes de règles pré-construites
├── dictionary.conf.default               # corrections ASR communes
├── continuation.conf.default             # mots déclencheurs par langue
└── short_text_keepcaps.conf.default      # exceptions acronymes

~/.config/dictee/                         # overrides utilisateur (fusionnés par-dessus)
├── rules.conf
├── dictionary.conf
└── short_text_keepcaps.conf
```

Les **défauts système** sont patchés à chaque upgrade de dictée. Les **fichiers utilisateur** ne sont jamais touchés — vos personnalisations sont toujours préservées.

---

## Syntaxe règles

Format : `[lang] /PATTERN/REPLACEMENT/FLAGS`

Où :

| Champ | Type | Valeurs |
|-------|------|---------|
| `lang` | ISO 639-1 | `fr`, `en`, `de`, `es`, `it`, `pt`, `uk`, ou `*` (toutes langues) |
| `PATTERN` | Regex Python | Syntaxe regex complète (lookaheads, groupes, backrefs) |
| `REPLACEMENT` | Chaîne | Supporte backrefs `\1`, `\2`, `\n`, `\t`, Unicode |
| `FLAGS` | Chaîne | `i` (insensible à la casse), `g` (global — toutes les occurrences), `m` (multiline), ou vide |

Les **commentaires** commencent par `#` jusqu'à la fin de ligne. Les **lignes vides** sont ignorées.

### Exemples de règles

```
# Mots de remplissage français (insensible casse, global)
[fr] /[,.\s]*\b(euh|euhm?|hum|ben|hein)\b[,.\s]*/ /ig

# Commande vocale anglaise "new line"
[en] /[,.\s]*new line[,.\s]*/\n/ig

# Toute langue : supprimer ponctuation de début
[*] /^[.,;:!?\s]+//

# Élisions françaises : "le arbre" → "l'arbre"
[fr] /\b(le|la|de|que|ne|se|ce|je|me|te)\s+([aàâeéèêiîoôuû])/\1'\2/ig

# Capitaliser après ponctuation de fin de phrase
[*] /([.!?])\s+([a-zà-ÿ])/\1 \U\2/g
```

### L'ordre compte

Les règles sont appliquées **haut-en-bas** dans le fichier de config. Si deux règles sont en concurrence, la première qui match gagne. Mettez les règles **larges** plus tard (après les spécifiques) pour éviter le sur-matching.

---

## Catégories de règles

Le `rules.conf.default` par défaut est organisé en **12 sections** (à ne pas confondre avec le pipeline en 12 étapes) :

| Section | But | Exemple |
|---------|-----|---------|
| 1. Annotations non-parole | Supprimer les marqueurs Whisper/Parakeet | `(inaudible)`, `[music]`, `<unk>` |
| 2. Mots de remplissage | Supprimer hésitations | `euh`, `hmm`, `um`, `mmm` |
| 3. Commandes vocales | Injecter ponctuation/retours ligne | `point`, `virgule`, `à la ligne` |
| 4. Protection acronymes | Préserver `SDK`, `API`, `GPT-4` | Passthrough sensible à la casse |
| 5. Variantes ASR | Normalisation forme canonique | `can not` → `can't` |
| 6. Élisions (FR/IT) | Injection apostrophe | `le arbre` → `l'arbre` |
| 7. Espacement | Normalisation espaces | Écraser les multi-espaces |
| 8. Ponctuation | Guillemets typographiques, ellipses, tirets | `...` → `…`, `--` → `—` |
| 9. Indices nombres | Ajustements pré-text2num | `vingt trois` → `vingt-trois` |
| 10. Capitalisation | Première lettre + début de phrase | |
| 11. Fallback cyrillique (FR) | Fix Parakeet fausse détection FR→RU | |
| 12. Finition finale | Nettoyer espaces trailing, symboles parasites | |

Total : ~500 règles livrées dans la config par défaut.

---

## Syntaxe dictionnaire

Format : une paire `mot=remplacement` par ligne, optionnellement préfixée par `[lang]`.

```
# Noms propres toutes langues
[*] Raphaël=Raphaël
[*] dictee=dictée

# Termes techniques (anglais)
[en] gpt=GPT
[en] api=API
[en] sdk=SDK

# Mots mal reconnus (français)
[fr] disette=dictée
[fr] ssh=SSH
[fr] api=API
```

Le dictionnaire est **sensible à la casse** par défaut. Utilisez `[fr-i]` (avec suffixe `-i`) pour les entrées insensibles à la casse par langue :

```
[fr-i] bonjour=Bonjour     # matche "bonjour", "Bonjour", "BONJOUR"
```

### Ordre des opérations

1. La section "variantes" des règles tourne d'abord → normalise la sortie ASR
2. La substitution du dictionnaire tourne ensuite → corrige ce qui reste
3. Les règles restantes (pré-LLM) traitent le texte nettoyé

Cet ordre est important : si le dictionnaire tournait avant les variantes, il vous faudrait N entrées de dictionnaire par variante de mot.

---

## Jeux de règles par langue

dictée fournit des **valeurs par défaut curées** pour 7 langues :

| Langue | Nb règles | Couverture |
|--------|-----------|------------|
| `en` | ~60 | Commandes vocales, contractions, erreurs communes |
| `fr` | ~120 | Le plus complet — élisions, continuation, fallback cyrillique, nombres |
| `de` | ~45 | Remplissages, commandes vocales, mots composés |
| `es` | ~35 | Remplissages, ponctuation inversée `¿`, `¡` |
| `it` | ~35 | Élisions, remplissages |
| `pt` | ~30 | Remplissages, variantes PT-PT + PT-BR |
| `uk` | ~25 | Normalisation ponctuation cyrillique |

**Non livrés** (mais supportés par Parakeet) : néerlandais, russe, polonais, tchèque, slovaque, slovène, croate, bulgare, roumain, hongrois, grec, baltiques, nordiques, finnois. Les utilisateurs peuvent ajouter leurs propres règles `[xx]` — contributions via PR bienvenues.

---

## Commandes vocales

> **Référence :** voir [Commandes vocales](fr-Voice-Commands) pour la liste complète des commandes vocales par langue.

```mermaid
flowchart LR
    A["🎙 Parlé"] --> B{"Règle regex ?"}
    B -- "virgule" --> C1[","]
    B -- "à la ligne" --> C2["\\n"]
    B -- "point d'interrogation" --> C3["?"]
    B -- "new line" --> C4["\\n"]
    B -- "pas de match" --> D["Garde le mot"]
    C1 --> E["📝 Sortie"]
    C2 --> E
    C3 --> E
    C4 --> E
    D --> E
```

Les commandes vocales sont un cas d'usage majeur des règles. Exemples du set FR par défaut :

```
# Ponctuation combinée + retour ligne
[fr] /[,.\s]*point d'interrogation (?:[à|a] )?la ligne[,.\s]*/?\n/ig
[fr] /[,.\s]*virgule (?:[à|a] )?la ligne[,.\s]*/,\n/ig

# Ponctuation simple
[fr] /[,.\s]*point d'interrogation[,.\s]*/?/ig
[fr] /[,.\s]*virgule[,.\s]*/,/ig
[fr] /[,.\s]*deux points[,.\s]*/:/ig

# Retour ligne seul
[fr] /^[,.\s]*(?:[àÀaA] )?la ligne[,.\s]*/\n/igm
```

La partie délicate : Parakeet-TDT produit la **ponctuation native** pour la plupart des phrases, donc vous voyez `. la ligne` plutôt que `point la ligne`. Les deux formes doivent matcher — d'où les règles dupliquées "forme texte" + "forme symbole".

Voir le jeu complet commenté dans `rules.conf.default` à `/usr/share/dictee/`.

---

## Tester les règles en direct

L'**onglet Règles** de l'assistant de configuration inclut un panneau de test en direct :

1. Tapez du texte ASR brut dans la boîte du haut
2. La sortie post-traitée apparaît dans la boîte du bas
3. Cliquez sur n'importe quelle règle matchée dans la sidebar droite pour voir avant/après
4. Éditez les règles à gauche, la sortie se met à jour instantanément

Vous pouvez aussi tester depuis la ligne de commande :

```bash
# Test one-shot
echo "Bonjour virgule comment allez-vous" | dictee-postprocess --lang fr
# → "Bonjour, comment allez-vous"

# Pipeline complet + LLM
echo "rough asr output" | dictee-postprocess --lang en --llm-position last

# Tester un fichier de règles spécifique
dictee-test-rules --rules ~/mes-regles-custom.conf
```

---

## Protection ReDoS

Les patterns regex sont compilés avec un **wrapper de timeout** pour prévenir le backtracking catastrophique :

```python
# Interne à dictee-postprocess
compiled = re.compile(pattern, flags)
result = timeout_regex_sub(compiled, replacement, text, timeout_ms=100)
```

Si un pattern prend > 100 ms sur une entrée typique, la règle est sautée avec un warning. Cela empêche une règle malveillante (ou juste mal écrite) de geler le pipeline.

Il y a une suite de 25 tests spécifiquement pour la protection ReDoS dans `tests/test-postprocess.py` — toute nouvelle règle dans `rules.conf.default` doit la passer.

---

## Import / export

**Exporter vos règles pour partage :**

```bash
# Exporter règles utilisateur + dictionnaire
tar czf mes-regles-dictee.tar.gz \
  ~/.config/dictee/rules.conf \
  ~/.config/dictee/dictionary.conf \
  ~/.config/dictee/short_text_keepcaps.conf
```

**Importer les règles de quelqu'un d'autre :**

```bash
tar xzf leurs-regles.tar.gz -C ~/
# Pas de redémarrage — la prochaine dictée prend en compte les nouvelles règles
```

Pas de versioning du format de règles pour l'instant — le format `[lang] /pat/repl/flags` est stable depuis la v1.0.

---

## Variantes ASR

La section "variantes" normalise les différences de sortie entre backends ASR :

```
# Whisper sort parfois "can not", Parakeet sort "can't"
[en] /\b(cant|can not|can't)\b/can't/ig

# Vosk sort les noms propres en minuscules que d'autres capitalisent
[en] /\b(united states|u\.?s\.?a\.?)\b/United States/i

# Whisper ajoute un "uhh" parasite sur audio court
[en] /^\s*uhh?\s+//i
```

C'est pourquoi les règles tournent **avant** le dictionnaire — vous voulez une forme canonique d'abord, puis une entrée de dictionnaire par mot (pas N).

---

## Étapes suivantes

- [Post-Processing-Overview](fr-Post-Processing-Overview) — où les règles se placent dans le pipeline en 12 étapes
- [LLM-Correction](fr-LLM-Correction) — quand les règles ne suffisent pas, le LLM polit le reste
- [Numbers-Dates-Continuation](fr-Numbers-Dates-Continuation) — les règles numériques sont séparées du regex
- [CLI-Reference](fr-CLI-Reference#dictee-test-rules) — tester les règles depuis le terminal
