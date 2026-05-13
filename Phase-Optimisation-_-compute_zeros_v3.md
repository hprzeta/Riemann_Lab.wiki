# Phase Optimisation — `compute_zeros_v3.py`

# Ligne 2 — lien Étape 1 (corriger selon le vrai nom de ta page)
> **Lien parent :** [[Étape 1 – Calcul des zéros non triviaux]]

# Ligne 3 — lien PDF (ajouter le -5)
> **Rapport PDF :** [analyse_problemes_v2_v3_phase0_20260511-5.pdf](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/pdf/optimisation/analyse_problemes_v2_v3_phase0_20260511-5.pdf)  
> **Date :** 11–13 mai 2026  
> **Statut :** 🟡 En cours — benchmarks GPU en attente (reboot NVIDIA)

---

## Sommaire

1. [Contexte — pourquoi optimiser](#1-contexte)
2. [10 problèmes identifiés et résolus](#2-problèmes-résolus)
3. [Architecture v3 — 5 fichiers](#3-architecture-v3)
4. [Gains mesurés](#4-gains-mesurés)
5. [Benchmarks de performance 15 min](#5-benchmarks-15-min)
6. [GPU GTX 960M — intégration CuPy](#6-gpu-gtx-960m)
7. [Fichiers générés](#7-fichiers-générés)
8. [Prochaines étapes](#8-prochaines-étapes)

---

## 1. Contexte

La v2 (`compute_zeros_v2.py`) calculait 10 142 zéros en **21 heures** — purement séquentielle, sans parallélisme, avec appels répétés à `mpmath.zeta()`. L'objectif de cette phase est de ramener ce temps à moins de 1 heure pour T=10 000, et de préparer le passage à T=100 000+.

**Entrée :** `compute_zeros_v2.py` — 21h pour 10 142 zéros  
**Sortie :** `compute_zeros_v3.py` — objectif < 30 min, Turing-Backlund validé

---

## 2. Problèmes résolus

| # | Problème | Gravité | Fichier | Statut |
|---|---|---|---|---|
| 1 | Durée 21h — mpmath.zeta() pour chaque t | 🔴 Haute | `riemann_siegel.py` | ✅ |
| 2 | θ(t) lent via `loggamma` | 🔴 Haute | `theta_rapide.py` | ✅ |
| 3 | Dépendance totale à `mpmath.zeta()` | 🟡 Moyenne | `riemann_siegel.py` | ✅ |
| 4 | Pas de validation Turing-Backlund | 🔴 Haute | `turing_validation.py` | ✅ |
| 5 | Pas de calcul parallèle | 🟡 Moyenne | `parallel_scanner.py` | ✅ |
| 6 | Précision 50 dps fixe pour tout | 🟡 Moyenne | `compute_zeros_v3.py` | ✅ |
| 7 | Double appel `zeta()` redondant | 🟡 Moyenne | `compute_zeros_v3.py` | ✅ |
| 8 | STEP trop grand → zéros manquants | 🔴 Haute | `compute_zeros_v3.py` | ✅ |
| 9 | `plt.show()` bloquant → log non généré | 🟢 Faible | `compute_zeros_v3.py` | ✅ |
| 10 | Bug affichage Turing (surplus ≠ manque) | 🟡 Moyenne | `turing_validation.py` | ✅ |

### Corrections mathématiques clés

**Formule de Riemann-Siegel** (remplace mpmath.zeta) :

$$Z(t) = 2\sum_{n=1}^{N} \frac{\cos(\theta(t) - t\ln n)}{\sqrt{n}} + R(t) \quad \text{avec } N = \left\lfloor\sqrt{\frac{t}{2\pi}}\right\rfloor$$

**θ(t) asymptotique** (remplace loggamma) :

$$\theta(t) = \frac{t}{2}\ln\frac{t}{2\pi} - \frac{t}{2} - \frac{\pi}{8} + \frac{1}{48t} + \frac{7}{5760t^3} + O(t^{-5})$$

**STEP sécurisé** :

$$\text{STEP} = \min\!\left(\frac{2\pi}{5\ln(T_{\max}/2\pi)},\ 0.10\right)$$

**Validation Turing — formule de Riemann–von Mangoldt** :

$$N(T) = \frac{\theta(T)}{\pi} + 1 + S(T) \quad \text{avec } S(T) = \frac{1}{\pi}\arg\zeta\!\left(\tfrac{1}{2}+iT\right)$$

---

## 3. Architecture v3

```
src/calculs/optimisation/
├── theta_rapide.py          # θ(t) asymptotique        — ×10 vs loggamma
├── riemann_siegel.py        # Z(t) formule RS           — ×50 vs mpmath.zeta
├── turing_validation.py     # N(T) Backlund             — complétude garantie
├── parallel_scanner.py      # 4 workers multiprocessing — ×4 parallèle
├── riemann_siegel_batch.py  # Z(t) vectorisé numpy/GPU  — ×7 à ×15
├── compute_zeros_v3.py      # Orchestrateur principal
└── benchmark_15min.py       # Comparaison CPU/batch/GPU
```

**Outputs générés par chaque run :**
```
calculs/v3_T{TMAX}_{date}/
├── zeros_v3_T{TMAX}_{date}.csv      # zéros trouvés
├── zeros_v3_T{TMAX}_{date}.png      # 3 graphiques
└── execution_v3_T{TMAX}_{date}.log  # journal complet
```

---

## 4. Gains mesurés

### T=1000, 4 workers

| Métrique | v2 | v3 | Gain |
|---|---|---|---|
| Durée | ~2h | 6.8 min | **×17** |
| Vitesse | 0.1 z/s | 1.6 z/s | **×16** |
| Validation Turing | ❌ absente | ✅ N(T) Backlund | — |
| Fichier log | ❌ absent | ✅ généré | — |
| LMFDB vérifié | 10 zéros | 20 zéros | ×2 |

### Correction importante — N(T) exact

La formule de Weyl exacte :

$$N(T) = \frac{T}{2\pi}\ln\frac{T}{2\pi e}$$

| T | N(T) correct | N(T) erroné (sans e) | Erreur |
|---|---|---|---|
| 1 000 | 649 | ~420 | -35% |
| 10 000 | 10 142 | ~7 300 | -28% |
| 100 000 | **138 067** | ~49 346 | **-64%** |

> ⚠️ Une estimation initiale incorrecte de N(100 000) = 49 346 (au lieu de 138 067) avait conduit à prévoir ~10h pour T=100 000. Le temps réel est **20–40h** sans batch.

---

## 5. Benchmarks de performance 15 min

### Usage du script

```bash
python benchmark_15min.py --mode cpu       --tmax 10000 --duree 15
python benchmark_15min.py --mode batch_cpu --tmax 10000 --duree 15
python benchmark_15min.py --mode batch_gpu --tmax 10000 --duree 15
```

### Résultats — T=10 000, tests concurrents (3 terminaux)

| Mode | Zéros | Vitesse | Évals | Note |
|---|---|---|---|---|
| CPU | 604 | 0.671 z/s | 9 302 | Gagnant en concurrent |
| BATCH_CPU | 540 | 0.599 z/s | 15 003 | Contention BLAS |
| BATCH_GPU | 542 | 0.602 z/s | 15 003 | GPU inactive (CuPy cassé) |

### Résultats — CPU seul (test équitable)

| # | t | Vitesse courante |
|---|---|---|
| 400 | 679 | 1.40 z/s |
| 419 | 705 | 1.36 z/s |

**Facteur de contention mesuré : ×2.1** (0.67 z/s concurrent vs 1.4 z/s seul)

### Explication : pourquoi le batch perd en concurrent

```
Temps total = Détection Z(t) [10–20%]  +  Affinage Illinois [80–90%]
                    ↑                              ↑
              batch aide ici              batch n'aide PAS ici
```

3 processus batch simultanés → contention BLAS (numpy multi-thread) + contention mpmath Illinois → zéros ratés.

> 📌 **Tests équitables batch_cpu et batch_gpu en attente** (après reboot NVIDIA)

---

## 6. GPU GTX 960M

### Spécifications

| Spec | Valeur |
|---|---|
| Modèle | NVIDIA GeForce GTX 960M |
| Cœurs CUDA | 640 |
| VRAM | 4 096 MB |
| CUDA Version | 12.2 |
| Compute Capability | 5.0 |

### Problèmes CuPy rencontrés

| Erreur | Cause | Solution |
|---|---|---|
| `libnvrtc.so.11.2 not found` | cupy-cuda11x sur CUDA 12 | `pip install cupy-cuda12x` |
| `module 'cupy' has no attribute 'cuda'` | Conflits cupy-cuda11x + cupy-cuda12x | Désinstaller tout, réinstaller cupy-cuda12x |
| GPU-Util = 0% | Mode `prime-select on-demand` | `sudo prime-select nvidia && sudo reboot` |

### Architecture double GPU laptop

| GPU | Rôle | CUDA |
|---|---|---|
| Intel HD Graphics 620 | Affichage écran (économe) | ❌ |
| NVIDIA GTX 960M | Calcul intensif | ✅ |

### Projection avec GPU active

| T_MAX | Zéros | v3 CPU seule | + batch CPU | + batch GPU 960M |
|---|---|---|---|---|
| 10 000 | 10 142 | ~1h | ~8 min | ~3–5 min |
| 100 000 | 138 067 | ~20h | ~4h | ~1h |
| 500 000 | ~750 000 | ~3 sem. | ~2 j | ~5h |

---

## 7. Fichiers générés

### Code source
- [`src/calculs/optimisation/theta_rapide.py`](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/src/calculs/optimisation/theta_rapide.py)
- [`src/calculs/optimisation/riemann_siegel_batch.py`](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/src/calculs/optimisation/riemann_siegel_batch.py)
- [`src/calculs/optimisation/parallel_scanner.py`](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/src/calculs/optimisation/parallel_scanner.py)
- [`src/calculs/optimisation/turing_validation.py`](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/src/calculs/optimisation/turing_validation.py)
- [`src/calculs/optimisation/compute_zeros_v3.py`](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/src/calculs/optimisation/compute_zeros_v3.py)
- [`src/calculs/optimisation/benchmark_15min.py`](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/src/calculs/optimisation/benchmark_15min.py)

### Rapport d'analyse
- [`pdf/optimisation/analyse_problemes_v2_v3_phase0_20260511-5.pdf`](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/pdf/optimisation/analyse_problemes_v2_v3_phase0_20260511-5.pdf) — 12 pages, formules LaTeX

---

## 8. Prochaines étapes

- [ ] **Reboot NVIDIA** → `sudo prime-select nvidia && sudo reboot`
- [ ] **Test batch_cpu équitable** → mesure gain réel vs CPU seul
- [ ] **Test batch_gpu équitable** → vérifier GPU-Util > 0% dans nvidia-smi
- [ ] **Lancer T=10 000** avec v3 validée → Turing COMPLET
- [ ] **Phase C** → module C avec libmpfr (×5–10 supplémentaire)
- [ ] **Phase Arb** → python-flint, version partielle Odlyzko-Schönhage

---

## Références

- [Rapport complet PDF](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/pdf/optimisation/analyse_problemes_v2_v3_phase0_20260511-5.pdf)
- [E.C. Titchmarsh — The Theory of the Riemann Zeta-Function, §4.12](https://archive.org/details/theoryofriemann00titc)
- [A. Turing — Some calculations of the Riemann zeta-function (1953)](https://doi.org/10.1112/plms/s3-3.1.99)
- [A. Odlyzko & A. Schönhage — Fast algorithms (1988)](https://doi.org/10.1090/S0002-9947-1988-0936813-0)
- [LMFDB — Zeros of ζ(s)](https://lmfdb.org/zeros/zeta/)

---

*Dernière mise à jour : 13 mai 2026*
