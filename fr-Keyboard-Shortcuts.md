🌐 Langue : [English](Keyboard-Shortcuts) | **Français**

# Raccourcis Clavier

dictée utilise des **raccourcis clavier globaux** pour déclencher la dictée sans toucher la souris. Le raccourci est associé par l'[assistant de configuration](fr-Installation) au premier lancement et peut être re-associé plus tard via l'UI de setup ou directement dans les paramètres de raccourcis de votre bureau.

**Deux raccourcis** sont configurés : un pour la **dictée simple** (transcrire dans la langue source) et un pour la **dictée + traduction** (transcrire puis traduire dans la langue cible choisie). Les deux défaut à **F9** et sont personnalisables.

<p align="center">
  <img src="https://raw.githubusercontent.com/rcspam/dictee/master/assets/screenshots-vm/setup-shortcut.png" alt="dictee-setup — panneau Raccourci clavier" width="960">
</p>

## Table des matières
- [Associations par défaut](#associations-par-défaut)
- [Comment dictée capture les raccourcis](#comment-dictée-capture-les-raccourcis)
- [Capture via l'assistant de configuration](#capture-via-lassistant-de-configuration)
- [KDE Plasma](#kde-plasma)
- [GNOME](#gnome)
- [Window managers en mosaïque](#window-managers-en-mosaïque)
  - [Sway](#sway)
  - [i3](#i3)
  - [Hyprland](#hyprland)
- [Daemon dictee-ptt (fallback universel)](#daemon-dictee-ptt)
- [Mode double-tap](#mode-double-tap)
- [Dépannage](#dépannage)

---

## Associations par défaut

| Action | Raccourci par défaut | Personnalisable |
|--------|----------------------|-----------------|
| **Basculer la dictée** | `F9` | Oui |
| **Basculer dicter + traduire** | `Alt+F9` | Oui |
| **Basculer l'[aide-mémoire des commandes vocales](fr-Voice-Commands#aide-mémoire-flottant)** | `Shift+F9` | Oui |
| **Annuler l'enregistrement en cours** | `Échap` (pendant l'overlay animation-speech) | Non |

Les raccourcis traduction et aide-mémoire reprennent tous deux la même touche physique que la dictée (ici `F9`) avec un modificateur en plus — choisi via un combo dans `dictee-setup` (*Même touche + Alt / Ctrl / Ctrl+Alt / Maj / Super*, *Touche séparée*, *Désactivé*). Modificateurs par défaut : `Alt` pour la traduction, `Maj` pour l'aide-mémoire (depuis v1.3.4 — auparavant `Ctrl+Alt` en v1.3.1 et antérieures, puis brièvement `Désactivé` en v1.3.2/v1.3.3 à cause d'une collision `Ctrl+Alt+Fn` avec les TTY).

**Pourquoi F9 ?** Il n'est presque jamais mappé par défaut sur aucune distro, fonctionne avec tous les layouts clavier (pas de combinaison avec modificateurs, pas de conflit avec les raccourcis d'éditeurs), et est physiquement facile à atteindre.

F9 se traduit en keycode Linux `67` (visible dans `xev`, `wev`, ou le dialogue de capture du setup dictée).

---

## Comment dictée capture les raccourcis

dictée supporte **trois** mécanismes de raccourcis, par ordre de préférence :

### 1. Raccourcis natifs du bureau (KDE / GNOME)

Quand disponible, l'assistant de configuration écrit le raccourci directement dans la base de données de raccourcis de votre bureau :

- **KDE** : via `kglobalshortcutsrc` + activation D-Bus `kglobalaccel`
- **GNOME** : via `gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings`

C'est le chemin le plus fiable — le raccourci fonctionne même sur Wayland, respecte le changement de layout clavier, et est désactivé proprement à la déconnexion.

### 2. Daemon `dictee-ptt` (fallback universel)

Quand les raccourcis natifs ne sont pas applicables (WM en mosaïque, setups minimaux), `dictee-ptt` tourne comme service systemd utilisateur et écoute directement `/dev/input/event*` pour les keycodes configurés. Fonctionne sur **tout** compositeur mais nécessite que l'utilisateur soit dans le groupe `input`.

### 3. Binding manuel (WM en mosaïque)

Pour Sway / i3 / Hyprland, vous ajoutez une ligne à votre config WM :

```
bindsym F9 exec dictee
bindsym Mod1+F9 exec dictee --translate
```

L'assistant de configuration affiche la ligne exacte pour votre WM.

---

## Capture via l'assistant de configuration

Quand vous cliquez sur **« Capturer le raccourci »** dans le wizard :

1. Un dialogue apparaît vous demandant **d'appuyer sur la touche** (ou combo) que vous voulez
2. `dictee-ptt` est temporairement mis en pause pour que la touche atteigne Qt (au lieu d'être consommée par dictee-ptt)
3. Qt reçoit le keyCode et les modificateurs
4. Le wizard mappe le keyCode sur un nom lisible (`F9`, `Alt+F9`, `Super+Espace`…)
5. Vous confirmez, et le wizard écrit le raccourci dans le bon backend (KDE/GNOME/dictee-ptt)

Pourquoi pauser dictee-ptt pendant la capture : sinon dictee-ptt intercepterait F9 et démarrerait une dictée au lieu de laisser Qt voir l'appui. Le handshake pause + reprise est dans `dictee-setup.py:2581-2598`.

---

## KDE Plasma

Le wizard écrit dans `~/.config/kglobalshortcutsrc` :

```ini
[com.github.rcspam.dictee.desktop]
_k_friendly_name=Dictée
dictee=F9,F9,Démarrer la dictée
dictee-translate=Alt+F9,Alt+F9,Démarrer la dictée avec traduction
```

Puis active via D-Bus :

```bash
qdbus6 org.kde.kglobalaccel /kglobalaccel org.kde.KGlobalAccel.setShortcut ...
```

Cela signifie que le raccourci est **effectif immédiatement** sans déconnexion. Changer via **Paramètres système → Raccourcis → Raccourcis personnalisés → Dictée** marche aussi (UI KDE standard).

---

## GNOME

Le wizard écrit dans GSettings :

```bash
gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/dictee/']"

gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/dictee/ name 'Dictée'
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/dictee/ command '/usr/bin/dictee'
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/dictee/ binding 'F9'
```

Prend effet immédiatement — pas de redémarrage. Aussi visible dans **Paramètres → Clavier → Voir et personnaliser les raccourcis → Raccourcis personnalisés**.

---

## Window managers en mosaïque

### Sway

Ajouter à `~/.config/sway/config` :

```bash
bindsym F9 exec /usr/bin/dictee
bindsym Mod1+F9 exec /usr/bin/dictee --translate
bindsym Mod4+F9 exec /usr/bin/dictee --meeting   # optionnel : mode meeting
```

Reload : `swaymsg reload`.

### i3

Ajouter à `~/.config/i3/config` :

```bash
bindsym F9 exec --no-startup-id /usr/bin/dictee
bindsym Mod1+F9 exec --no-startup-id /usr/bin/dictee --translate
```

Reload : `i3-msg reload`.

### Hyprland

Ajouter à `~/.config/hypr/hyprland.conf` :

```conf
bind = , F9, exec, /usr/bin/dictee
bind = ALT, F9, exec, /usr/bin/dictee --translate
```

Reload : `hyprctl reload`.

---

## Daemon dictee-ptt

`dictee-ptt` est le **fallback universel** — il fonctionne sur tout compositeur, tout WM, avec ou sans environnement de bureau. Il écoute `/dev/input/event*` directement via `evdev`.

**Usage** (géré automatiquement par le wizard) :

```bash
dictee-ptt [--mode=toggle|hold] [--key=67] [--key-translate=67] [--mod-translate=alt]
```

Modes :

- **`toggle`** (défaut) : appuyer une fois pour démarrer, appuyer à nouveau pour arrêter
- **`hold`** : appuyer et maintenir pour enregistrer, relâcher pour arrêter + transcrire (style talkie-walkie)

Touches séparées pour dicter vs traduire :

```bash
# F9 dicter, F10 traduire
dictee-ptt --mode=toggle --key=67 --key-translate=68

# F9 dicter, Alt+F9 traduire
dictee-ptt --mode=hold --key=67 --key-translate=67 --mod-translate=alt
```

### L'utilisateur doit être dans le groupe `input`

`/dev/input/event*` nécessite une appartenance au groupe :

```bash
sudo usermod -aG input $USER
# déconnecter et reconnecter
```

L'assistant de configuration vérifie ça et vous prévient si ça manque.

### Référence keycodes

```
F1=59   F2=60   F3=61   F4=62   F5=63   F6=64
F7=65   F8=66   F9=67   F10=68  F11=87  F12=88
ESC=1   SPACE=57
```

Utilisez `evtest` pour trouver des touches personnalisées (p. ex. touches média sur portables).

### Déclencher la dictée avec un bouton de souris ou une touche personnalisée

Si vous voulez démarrer la dictée avec autre chose qu'une vraie touche de clavier — un bouton de souris en plus, un pédalier USB, un mini-clavier programmable — vous utilisez probablement un outil comme **logiops** (souris Logitech), **keyd**, **kanata**, **xremap**, **input-remapper**, ou similaire.

Ces outils fonctionnent en créant un petit « faux clavier » qui envoie la touche de votre choix (F9 par exemple). Souci : dictée **ignore ces faux claviers par défaut**, parce qu'elle s'en sert elle-même en interne et veut éviter d'écouter sa propre sortie.

**La méthode facile : depuis l'interface de configuration**

Ouvrez `dictee-setup` → onglet **Raccourcis** → champ **Périphériques d'entrée supplémentaires** → cliquez sur **Détecter…**. Une fenêtre liste les claviers virtuels présents sur votre système ; cochez ceux que dictée doit écouter, validez par OK, puis Appliquer. Le daemon redémarre tout seul.

**La méthode manuelle : éditer le fichier de configuration**

1. Listez les périphériques d'entrée de votre système :

   ```bash
   cat /proc/bus/input/devices | grep -E "^N:|^H:.*kbd"
   ```

2. Trouvez la ligne qui correspond à votre outil. Noms courants :

   | Outil | Nom typique |
   |---|---|
   | logiops | `LogiOps Virtual Input` |
   | keyd | `keyd virtual keyboard` |
   | kanata | `Kanata Virtual KB` |
   | xremap | `xremap` |
   | input-remapper | `<nom de votre périphérique source> mapped` |

3. Ouvrez `~/.config/dictee.conf` et ajoutez cette ligne (en remplaçant par votre nom) :

   ```ini
   DICTEE_PTT_EXTRA_DEVICES="LogiOps Virtual Input"
   ```

   Plusieurs périphériques, séparés par des virgules :

   ```ini
   DICTEE_PTT_EXTRA_DEVICES="LogiOps Virtual Input,keyd virtual keyboard"
   ```

   Pas besoin du nom complet — un fragment suffit, et les majuscules ne comptent pas :

   ```ini
   DICTEE_PTT_EXTRA_DEVICES="logiops,keyd"
   ```

4. Redémarrez dictée :

   ```bash
   systemctl --user restart dictee-ptt.service
   ```

C'est tout — votre bouton de souris (ou pédalier, ou touche programmable) déclenche maintenant la dictée comme s'il s'agissait d'une vraie touche du clavier.

**Une sécurité reste active :** dictée continue d'ignorer ses propres outils internes (`dotool`, `dictee-ptt-passthrough`) peu importe ce que vous mettez dans cette option. Vous ne pouvez rien casser en ajoutant trop de noms.

*Disponible depuis la version 1.3.5.*

---

## Mode double-tap

Les appuis accidentels sont un vrai problème — effleurer F9 en tapant déclenche des dictées indésirables. Le **mode double-tap** exige deux appuis rapides (< 400 ms d'écart) pour démarrer/arrêter la dictée :

```bash
dictee-ptt --mode=double-tap --key=67
```

Intervalle de tap configurable via `--double-tap-ms=400` (millisecondes).

**Compromis** : démarrage plus lent (vous devez presser deux fois), mais plus d'activations accidentelles. Recommandé si vous utilisez un clavier de portable où F9 est proche d'autres fonctions.

Réglage via **Setup Wizard → Raccourcis → Avancé → Double-tap**.

---

## Dépannage

### Raccourci ne déclenche pas

1. **Vérifier que dictee-ptt tourne** :
   ```bash
   systemctl --user status dictee-ptt
   ```
2. **Vérifier l'appartenance au groupe input** :
   ```bash
   groups | grep input
   ```
   Si manquant : `sudo usermod -aG input $USER` + déconnecter/reconnecter.
3. **Vérifier le keycode** :
   ```bash
   sudo evtest /dev/input/event3  # remplacer 3 par votre clavier
   # appuyer F9, confirmer que keycode 67 est loggé
   ```
4. **Vérifier si une autre app capture F9** : fermer votre IDE, extensions navigateur, outils de capture d'écran.

### Raccourci marche une fois puis arrête

Généralement indique que le grab de session KDE a expiré. **Redémarrer dictee-ptt** :

```bash
systemctl --user restart dictee-ptt
```

Ou redémarrer le daemon de raccourcis KDE :

```bash
kquitapp5 kglobalaccel && sleep 1 && kglobalaccel5 &   # Plasma 5
# Pas d'équivalent sur Plasma 6 ; redémarrer la session
```

### Raccourci consommé silencieusement par une autre app

Certaines apps (VS Code, Firefox, Zoom) grab les touches F au niveau du window-manager avant que le daemon de raccourcis ne les voie. Contournement : utiliser un combo unique (`Super+F9` au lieu de `F9`) ou remapper l'app conflictuelle.

Voir [Troubleshooting](fr-Troubleshooting) pour plus.

---

## Étapes suivantes

- [Plasmoid-Widget](fr-Plasmoid-Widget) — déclencheur alternatif via clic widget
- [Tray-Icon](fr-Tray-Icon) — déclencheur alternatif via clic gauche tray
- [CLI-Reference](fr-CLI-Reference#dictee-ptt) — options complètes `dictee-ptt`
- [Troubleshooting](fr-Troubleshooting) — fixes spécifiques aux raccourcis
