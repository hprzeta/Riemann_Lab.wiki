> **Fichier :** Plancher-Hardware-Architecture.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-06-13

# 🏗️ Plancher Hardware & Architecture — Riemann_Lab

> Analyse des limites physiques du matériel et projection des performances
> pour le calcul des zéros non-triviaux de ζ(s) jusqu'à T = 100 000.

---

## 1. Architecture i7-7500U (machine de développement)

```
┌─────────────────────────────────────────────────────────────┐
│              Intel Core i7-7500U (Kaby Lake, 2016)          │
│                   2 cœurs physiques · 14 nm                  │
├──────────────────────────┬──────────────────────────────────┤
│       Cœur physique 0    │       Cœur physique 1            │
│  ┌──────────┬──────────┐ │  ┌──────────┬──────────┐        │
│  │ Thread 0 │ Thread 1 │ │  │ Thread 2 │ Thread 3 │        │
│  │ (HT)     │ (HT)     │ │  │ (HT)     │ (HT)     │        │
│  └──────────┴──────────┘ │  └──────────┴──────────┘        │
│  ┌──────────────────────┐│  ┌──────────────────────┐        │
│  │   L2 cache 256 KB    ││  │   L2 cache 256 KB    │        │
│  └──────────────────────┘│  └──────────────────────┘        │
├──────────────────────────┴──────────────────────────────────┤
│                    L3 cache 4 MB (partagé)                   │
├─────────────────────────────────────────────────────────────┤
│            RAM 8 GB DDR4 + SWAP 16 GB sur /mnt/data         │
├─────────────────────────────────────────────────────────────┤
│        FPU (×87/SSE/AVX2) — UNE par cœur physique          │
│        ⚠️  Hyper-Threading partage la FPU — pas ×2 réel     │
└─────────────────────────────────────────────────────────────┘

Fréquence : 2.7 GHz base · 3.5 GHz boost (court)
TDP : 15 W (mobile)
Workers utiles : 4 (via multiprocessing) — limité à 2 FPU réelles
```

### Conséquences pratiques

| Paramètre | Valeur |
|-----------|--------|
| Workers Python (multiprocessing) | 4 |
| FPU indépendantes (calcul flottant réel) | 2 |
| Gain HT effectif sur calcul FPU pur | ~20–30 % (pas ×2) |
| Mémoire maximale utile (RAM + swap) | ~20 GB |
| Swap `/mnt/data` (SSD ou HDD ?) | HDD → latence élevée si swap actif |

---

## 2. Formule du mur de latence

Le **mur de latence** est le goulot irréductible du pipeline v4.1 (séquentiel par zéro) :

$$
T_{\text{total}} = \frac{n \times n_{\text{iter}} \times t_{\text{appel}}}{W}
$$

| Symbole | Signification | Valeur typique (T=100 000) |
|---------|--------------|---------------------------|
| $n$ | nombre de zéros à trouver | ~138 000 |
| $n_{\text{iter}}$ | itérations Illinois par zéro | ~8–12 |
| $t_{\text{appel}}$ | durée d'un appel `arb_cdouble_hardy_z` ou `siegelz` | 0.05–1.0 ms selon $t$ |
| $W$ | workers parallèles effectifs | 4 |

**Exemple numérique** (v4.1, Arb, t moyen ≈ 50 000) :

$$
T_{\text{total}} \approx \frac{138\,000 \times 10 \times 0.15\,\text{ms}}{4} \approx 86\,\text{min}
$$

> ℹ️ GPU, RAM supplémentaire et swap **n'apparaissent pas** dans cette formule :
> le goulot est purement **sériel par zéro** (Illinois séquentiel).

---

## 3. Tableau de progression v1 → v12 (estimations et mesures)

| Version | Description | Durée T=100k (estimée/mesurée) | Gain cumulé | Levier principal |
|---------|-------------|-------------------------------|-------------|-----------------|
| v1 | mpmath pur, 1 worker | ~48 h | ×1 | Référence |
| v2 | mpmath + 4 workers | ~12 h | ×4 | Parallélisme |
| v3 | STEP adaptatif + vectorisation Z(t) | ~4 h | ×12 | Moins d'appels |
| v4.0 | Illinois C/libmpfr (PREC=170) | ~3 h | ×16 | Raffinement C |
| v4.1 | Z_vect_correct (masque booléen par point) | ~105 min ✅ **mesuré** | ×27 | Détection correcte |
| v5 | Intégration Arb/FLINT (`arb_cdouble_hardy_z`) | ~85–100 min (estimé) | ×29–34 | ×27 vs mpmath.siegelz |
| v6 | Illinois pur C + `.so` ctypes | ~40–60 min | ×48–72 | Raffinement 100 % C |
| v7 | Segmentation proportionnelle $1/\sqrt{t}$ + overlap | ~35–50 min | ×58–82 | Équilibrage charge |
| v8 | Suppression mpmath.siegelz → Arb seul | ~30–40 min | ×72–96 | Zéro appel Python |
| v9 | 4 vrais cœurs (machine 4C/8T) | ~15–20 min | ×144–192 | Hardware |
| v10 | Compilation LLVM + AVX2 manuelle | ~10–15 min | ×192–288 | Vectorisation SIMD |
| v11 | Cache fa/fb scan→Brent | ~22 min (estimé) | ×3.3 (estimé) | Évals redondantes supprimées |
| **v12** | **Illinois hybride 2-phases + Arb + W=8** | **8.8 min ✅ mesuré** | **×8.2 vs v7** | **Z_rs_double Phase 1 (×4000) + Newton Arb Phase 2** |

> ⚠️ Les versions v3–v11 antérieures à v12 sont des estimations ou des mesures partielles.
> v12 est **entièrement mesurée** : 8.8 min · 0 manquant · Turing COMPLET ✅ · LMFDB 20/20 ✅.

---

## 4. Pourquoi le GPU est inutile ici

### Raison fondamentale : Illinois est un algorithme séquentiel

```
Algorithme Illinois (méthode de fausse position modifiée) :

  x0, x1 = borne gauche, borne droite
  for k in range(max_iter):
      x2 = x1 - f(x1) * (x1 - x0) / (f(x1) - f(x0))  ← dépend de x1
      if |f(x2)| < ε: break
      x0, x1 = ...    ← itération k+1 dépend de k
```

Chaque itération **dépend du résultat de la précédente** → pas de parallélisme intra-zéro.

### Raison matérielle : FPU partagée sur GTX 960M

| Composant | Unité FP | Précision native | Adapté à |
|-----------|----------|-----------------|----------|
| i7-7500U (CPU) | FPU x87/SSE/AVX2 | 64–80 bits | mpmath, Arb, Illinois |
| GTX 960M (GPU) | CUDA cores (1024) | 32 bits (FP32) | Rendu 3D, deep learning |

- Arb/FLINT travaille en **précision adaptative** (PREC=170 bits ici).
- CUDA ne supporte pas nativement les entiers 170 bits → émulation très lente.
- **Transfert CPU→GPU** (PCI-e) + **overhead CUDA** > gain pour 138 000 appels courts.
- Conclusion : **GTX 960M = zéro bénéfice** pour Illinois/Arb. Utile uniquement pour deep learning (Objectif 2).

---

## 5. Pourquoi Arb cdouble est adaptatif (coût croît avec t)

La formule de Riemann-Siegel requiert $N(t) = \lfloor\sqrt{t/2\pi}\rfloor$ termes :

$$
Z(t) \approx 2 \sum_{n=1}^{N(t)} \frac{\cos(\theta(t) - t\ln n)}{\sqrt{n}} + R(t)
$$

| Valeur de t | N(t) = ⌊√(t/2π)⌋ | Durée approximative par appel |
|-------------|-------------------|-------------------------------|
| t = 100 | 4 | ~0.02 ms |
| t = 1 000 | 13 | ~0.05 ms |
| t = 10 000 | 40 | ~0.15 ms |
| t = 100 000 | 126 | ~0.50 ms |
| t = 1 000 000 | 399 | ~1.5 ms |

> La complexité par appel est en $O(\sqrt{t})$, donc $T_{\text{total}}$ pour atteindre $T$ croît en $O(T^{3/2})$.

**Conséquence directe** : un STEP fixe devient dangereux aux grandes valeurs de $t$.
La condition mathématique de complétude impose :

$$
\text{STEP}(t) < \frac{\pi}{\ln(t/2\pi)}
$$

D'où la stratégie de STEP adaptatif par plage :

| Plage t | STEP utilisé | Justification |
|---------|-------------|---------------|
| 0 – 1 000 | 0.100 | Zéros bien espacés |
| 1 000 – 10 000 | 0.050 | Espacement réduit |
| 10 000 – 100 000 | 0.020 | Condition $\pi/\ln(t/2\pi) \approx 0.036$ à t=100k |

---

## 6. Planchers absolus de performance

### Sur l'i7-7500U actuel

```
Plancher théorique i7-7500U (2 FPU, 4 workers HT) :
  ┌────────────────────────────────────────────────────────┐
  │  T = 100 000 : ~60–90 min  (mesuré : 105 min en v4.1)  │
  │  Plancher absolu avec Arb + C pur : ~45–60 min         │
  │  Impossible de descendre sous ~30 min sur ce CPU       │
  └────────────────────────────────────────────────────────┘
```

### Comparaison matérielle

| Machine | Cœurs / threads | FPU | Plancher T=100k | Coût |
|---------|----------------|-----|----------------|------|
| i7-7500U (actuel) | 2C / 4T | 2 | ~45–60 min | 0 € |
| Ryzen 7 / i7-12th (8C/16T) | 8C / 16T | 8 | ~10–15 min | ~500 € |
| Serveur 16 vCPU (cloud) | 16 vCPU | 16 | ~5–8 min | ~0.50 $/h |
| Cloud 32 vCPU (optimisé CPU) | 32 vCPU | 32 | ~2–3 min | ~1.50 $/h |

> **Règle pratique** : chaque doublement de vrais cœurs FPU divise le temps par ~2.
> HT (Hyper-Threading) ne divise que par ~1.2–1.3 sur du calcul FPU pur.

---

## 7. Roadmap hardware recommandée

```
Phase actuelle  ──► i7-7500U + Arb + C pur (v5→v6)
                    Cible : ~60 min pour T=100k
                    Action : finaliser illinois_mpfr.c + .so ctypes

Phase suivante  ──► Cloud spot (AWS c5.4xlarge, 16 vCPU, ~0.34 $/h)
                    Cible : ~5–8 min pour T=100k
                    Action : script de déploiement + packaging

Phase finale    ──► Extension T=1 000 000 (cloud + Odlyzko-Schönhage)
                    Complexité : O(T polylog T) au lieu de O(T^{3/2})
                    Cible : ~30 min pour T=1 000 000
```

---

## Voir aussi

- [[Etape-1-Calcul-des-zéros-non-triviaux]] — pipeline v4.1 complet
- [[Optimisation-Pourquoi-le-calcul-va-vite]] — analyse des leviers d'optimisation
- [[Bibliotheques]] — Arb/FLINT, libmpfr, libgmp
- [[STACK]] — roadmap, outils, matériel
- [[analyse_problemes_v4_1_v5]] — transition v4.1 → v5

---

*Plancher-Hardware-Architecture.md · wiki racine · branche master · hprzeta · MAJ 2026-06-13 · 145 lignes*
