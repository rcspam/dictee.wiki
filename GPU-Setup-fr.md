🌐 Langue : [English](GPU-Setup) | **Français**

# Configuration GPU

dictée exécute l'inférence ASR et la diarisation sur GPU NVIDIA via **ONNX Runtime + CUDA 12**. L'inférence GPU est **5 à 20× plus rapide** que sur CPU selon le modèle et la durée audio. La [traduction Canary intégrée](ASR-Backends-fr#canary) et la [Diarisation](Diarization-fr) temps-réel nécessitent essentiellement un GPU.

Cette page détaille les prérequis CUDA par distribution, la matrice pilote/toolkit/cuDNN, la logique de détection GPU utilisée par dictée, et le comportement de fallback CPU lorsque la détection échoue.

## Table des matières
- [Matériel supporté](#matériel-supporté)
- [Vue d'ensemble des prérequis](#prérequis)
- [Vérification du pilote NVIDIA](#vérification-du-pilote-nvidia)
- [Configuration par distribution](#configuration-par-distribution)
  - [Ubuntu 24.04 / 24.10](#ubuntu-2404-2410)
  - [Ubuntu 22.04 LTS](#ubuntu-2204)
  - [Debian 12+](#debian-12)
  - [Fedora 40+](#fedora-40)
  - [Arch Linux](#arch-linux)
- [Bibliothèques CUDA / cuDNN intégrées](#cuda-cudnn-intégrées)
- [Logique de détection](#logique-de-détection)
- [Fallback CPU](#fallback-cpu)
- [AMD ROCm / Intel oneAPI](#amd-rocm--intel-oneapi)
- [Dépannage](#dépannage)

---

## Matériel supporté

| Famille GPU | Compute capability | Supporté |
|-------------|-------------------|----------|
| NVIDIA Ampere (RTX 3000, A100) | 8.0–8.6 | ✅ Entièrement supporté |
| NVIDIA Ada Lovelace (RTX 4000, L40) | 8.9 | ✅ Entièrement supporté |
| NVIDIA Turing (RTX 2000, T4) | 7.5 | ✅ Entièrement supporté |
| NVIDIA Volta (V100) | 7.0 | ✅ Supporté |
| NVIDIA Pascal (GTX 10xx, P100) | 6.0–6.1 | ✅ Supporté (minimum) |
| NVIDIA Maxwell (GTX 9xx) | 5.0–5.2 | ❌ Trop ancien pour CUDA 12 |
| NVIDIA Blackwell (RTX 5000) | 10.0+ | ⚠ Pilotes récents requis |
| GPU AMD | — | ❌ Fallback CPU uniquement |
| Intel Arc / Xe | — | ❌ Fallback CPU uniquement (OpenVINO planifié) |

**VRAM minimum** : 4 Go pour Vosk/Whisper-tiny, 6 Go pour Parakeet-TDT (audio court), 8 Go pour Canary-1B, 12+ Go pour audio long + diarisation. Voir [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive-fr#utilisation-vram--limites-durée) pour la matrice complète VRAM / durée.

---

## Prérequis

| Composant | Minimum | Recommandé | Raison |
|-----------|---------|------------|--------|
| **Pilote NVIDIA** | 535.x | 550+ | Compatibilité CUDA 12 |
| **Runtime CUDA** | 12.0 | 12.4+ | Intégré au paquet via venv pip (pas d'install système) |
| **cuDNN** | 9.x | 9.5+ | Requis pour `libcudnn9-cuda-12` |
| **Noyau** | 5.15+ | 6.1+ | Compatibilité module DKMS |
| **glibc** | 2.35+ | 2.38+ | Base Ubuntu 22.04 / Fedora 40 |

Depuis la v1.3, le paquet CUDA intègre les bibliothèques runtime CUDA en interne (via venv pip) — vous n'avez besoin que du pilote NVIDIA et de `libcudnn9` sur le système. Pas besoin d'installer `cuda-toolkit` ou de configurer `LD_LIBRARY_PATH` manuellement.

---

## Vérification du pilote NVIDIA

Avant d'installer dictee-cuda, vérifiez le pilote :

```bash
nvidia-smi
```

Sortie attendue (extrait) :

```
+---------------------------------------------------------------------+
| NVIDIA-SMI 550.xx    Driver Version: 550.xx    CUDA Version: 12.4   |
+-------------------------------+---------------------+---------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A| Volatile Uncorr.|
|=================================================================|
|   0  NVIDIA GeForce RTX 4070 Laptop GPU     On | 00000000:01:00.0  On |
+-------------------------------+---------------------+---------------+
```

Si `nvidia-smi` est absent ou signale « no devices found », installez le pilote propriétaire NVIDIA via l'outillage habituel de votre distribution (voir sections par distro ci-dessous).

---

## Configuration par distribution

### Ubuntu 24.04 / 24.10

```bash
# Pilote (si non installé)
sudo ubuntu-drivers install nvidia-driver-550

# Ajouter le dépôt CUDA NVIDIA pour libcudnn9
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update

# Installer le paquet CUDA de dictée
sudo apt install ./dictee-cuda_1.3.0_amd64.deb
```

### Ubuntu 22.04

Identique à 24.04 mais remplacer `ubuntu2404` → `ubuntu2204` dans l'URL du keyring CUDA :

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
```

### Debian 12+

```bash
# Pilote via non-free-firmware
sudo apt install nvidia-driver linux-headers-amd64

# Dépôt CUDA (Debian 12)
wget https://developer.download.nvidia.com/compute/cuda/repos/debian12/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update

sudo apt install ./dictee-cuda_1.3.0_amd64.deb
```

### Fedora 40+

```bash
# Pilote via RPM Fusion
sudo dnf install akmod-nvidia xorg-x11-drv-nvidia-cuda

# Dépôt CUDA (exemple Fedora 41)
sudo dnf config-manager addrepo --from-repofile=\
  https://developer.download.nvidia.com/compute/cuda/repos/fedora41/x86_64/cuda-fedora41.repo

sudo dnf install ./dictee-cuda-1.3.0-1.x86_64.rpm
```

> Sur Fedora, attendez ~5 minutes après l'installation d'akmod pour que le module noyau se compile, puis redémarrez avant de lancer `nvidia-smi`.

### Arch Linux

Arch fournit CUDA et cuDNN dans le dépôt officiel `extra` :

```bash
sudo pacman -S nvidia nvidia-utils cuda cudnn

# Build AUR avec CUDA
git clone https://github.com/rcspam/dictee.git
cd dictee
PKGBUILD_FLAGS="cuda,sortformer" makepkg -si
```

---

## CUDA / cuDNN intégrées

Depuis la v1.3, le paquet CUDA intègre les bibliothèques runtime CUDA via venv pip à `/usr/lib/dictee/venv-cuda/lib/python3.x/site-packages/nvidia/` :

- `libcublas.so.12`
- `libcublasLt.so.12`
- `libcudart.so.12`
- `libcufft.so.11`
- `libcurand.so.10`
- `libcusolver.so.11`
- `libcusparse.so.12`
- `libonnxruntime_providers_cuda.so`

Le binaire `transcribe-daemon` positionne `LD_LIBRARY_PATH` et `ORT_DYLIB_PATH` au démarrage pour trouver ces libs intégrées. Cela signifie :

- ✅ Pas de pollution `LD_LIBRARY_PATH` dans votre shell
- ✅ Pas de conflit avec CUDA système (si vous avez `cuda-toolkit` installé pour un autre projet)
- ✅ Pas besoin d'installer `cuda-cudart-12` / `libcublas-12` à l'échelle du système

La seule dépendance système requise est **cuDNN 9** (`libcudnn9-cuda-12` sur Debian/Ubuntu, `libcudnn9` sur Fedora), tirée du dépôt CUDA NVIDIA.

---

## Logique de détection

dictée vérifie la disponibilité du GPU à trois endroits :

1. **À l'installation** — `install.sh` lance `nvidia-smi` et propose le choix CPU vs CUDA.
2. **Au démarrage du daemon** — `transcribe-daemon` interroge `ort::ExecutionProvider::CUDA` avant de charger le modèle. Si l'init CUDA échoue (pilote manquant, mauvaise version CUDA, mismatch cuDNN), il bascule sur CPU avec un warning dans le journal.
3. **À la transcription** — si le GPU manque de mémoire en cours de transcription (OOM sur long audio), l'erreur est remontée à l'utilisateur avec une suggestion de contournement.

Vérifier le backend courant :

```bash
journalctl --user -u dictee -n 20 | grep -iE "cuda|gpu|cpu"
```

Sortie attendue après succès init CUDA :

```
dictee[12345]: Loading Parakeet-TDT on CUDA execution provider
dictee[12345]: GPU: NVIDIA GeForce RTX 4070 Laptop GPU (8 GB)
```

---

## Fallback CPU

Si l'init CUDA échoue, dictée émet un warning et continue sur CPU :

```
dictee[12345]: CUDA init failed: libcudnn.so.9: cannot open shared object file
dictee[12345]: Falling back to CPU execution provider
```

L'inférence CPU fonctionne mais est plus lente (Parakeet-TDT ~0,8 s de latence chaude sur CPU vs ~0,16 s sur GPU pour une utterance de 5 s). La diarisation + transcription sur CPU marche pour des fichiers courts mais est impraticable pour des réunions.

**Forcer CPU** (contourner la détection) :

```bash
sudo systemctl --user stop dictee
DICTEE_FORCE_CPU=1 dictee-switch-backend asr parakeet
sudo systemctl --user start dictee
```

---

## AMD ROCm / Intel oneAPI

Non supportés actuellement. ONNX Runtime a des execution providers expérimentaux pour les deux, mais :

- **ROCm** — nécessite de recompiler ONNX Runtime depuis les sources avec `--use_rocm`. Non fourni dans les paquets pré-compilés.
- **OpenVINO** (Intel) — même histoire. Les contributions pour tester et packager une variante Intel sont bienvenues.

**Utilisateurs GPU AMD / Intel** : installez la variante CPU et attendez-vous à ~1 s de latence chaude pour des utterances courtes.

---

## Dépannage

Voir [Troubleshooting](Troubleshooting-fr#problèmes-gpu) pour la liste complète. Problèmes courants :

- **« GPU non détecté — fallback CPU silencieux »** → Vérifiez la sortie de `nvidia-smi` + le log noyau (`dmesg | grep -i nvidia`).
- **« CUDA OOM sur audio long »** → Découpez le fichier en chunks ≤ 10 min, ou utilisez le backend CPU. Voir [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive-fr#utilisation-vram--limites-durée).
- **« Mismatch version cuBLAS / cuDNN »** → Le paquet CUDA intègre cuBLAS via venv pip. Vérifiez que `libcudnn9-cuda-12` (Ubuntu/Debian) ou `libcudnn9` (Fedora) est installé depuis le dépôt CUDA NVIDIA.
- **Pilote trop ancien** → Passez au pilote NVIDIA 535+. Sur Ubuntu : `sudo ubuntu-drivers install nvidia-driver-550`.

---

## Étapes suivantes

- [ASR-Backends](ASR-Backends-fr) — quel backend profite le plus du GPU
- [Parakeet-TDT-Deep-Dive](Parakeet-TDT-Deep-Dive-fr) — détail VRAM, limites de durée
- [Diarization](Diarization-fr) — prérequis VRAM diarisation
- [Troubleshooting](Troubleshooting-fr) — problèmes spécifiques GPU
