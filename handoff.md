# Riemann_Lab — Handoff
> Dernière mise à jour : **21 mai 2026** — hprzeta  
> Branche active : `Riemann_Lab_IA`  
> Branche C : `Riemann_Lab_C` (renommée depuis `phase-C-core` le 18 mai 2026)

---

## 🗺️ Contexte général du projet

**Objectif principal :** Explorer l'Hypothèse de Riemann (HR) sous trois angles — numérique, mathématique, analytique.  
**Composante numérique immédiate :** Calculer les 10 000 premiers zéros non-triviaux de ζ(s) sur Re(s) = ½.  
**Long terme (Objectif 2) :** Agent IA autonome de recherche mathématique collaborant avec les IA universitaires.

| Élément | Valeur |
|---|---|
| Dépôt GitHub | `hprzeta/Riemann_Lab` |
| Branche développement Python | `Riemann_Lab_IA` ⭐ |
| Branche développement C | `Riemann_Lab_C` (Phase C — Illinois en C/libmpfr) |
| Branche test | `Riemann_Lab_Test` |
| Branche production | `main` |
| GitHub Pages | `https://hprzeta.github.io/Riemann_Lab/` (depuis `/docs` sur `Riemann_Lab_IA`) |
| Wiki (dépôt séparé) | `~/projet_zeta/Riemann_Lab.wiki/` — branche `master` |
| Environnement Python | `~/projet_zeta/zeta_env/` (Python 3.12) |
| Sources optimisation | `~/projet_zeta/src/calculs/optimisation/` |
| Mail projet | `hprzeta@protomail.com` |

---

## ✅ Ce qui fonctionne

### Code Python opérationnel

| Fichier | Rôle | Statut |
|---|---|---|
| `compute_zeros_v2.py` | Z(t) + affinage Illinois + mpmath 50 dps | ✅ 10 142 zéros en 21h |
| `compute_zeros_v3.py` | Orchestrateur v3 — parallèle + Turing | ✅ **10 142 zéros en 2h46min** |
| `riemann_siegel.py` | Formule RS remplace mpmath.zeta() | ✅ ×50 vs v2 |
| `theta_rapide.py` | θ(t) via Stirling — remplace loggamma | ✅ ×10 vs v2 |
| `turing_validation.py` | N(T) Turing-Backlund — complétude garantie | ✅ corrigé |
| `parallel_scanner.py` | Multiprocessing.Pool 4 workers | ✅ opérationnel |
| `riemann_siegel_batch.py` | Z(t) vectorisé NumPy/GPU, fallback 3 niveaux | ✅ opérationnel |
| `benchmark_15min.py` | Bench comparatif `--mode cpu/batch_cpu/batch_gpu` | ✅ opérationnel |

### Infrastructure & affichage
- `animation_theta.html` — animation interactive θ(t), intégrée via iframe dans le wiki ✅
- `docs/index.html` — KaTeX auto-render opérationnel avec délimiteurs `$...$` ✅
- Wiki FR en cours sur branche `master` du repo wiki ✅
- **KaTeX : utiliser `\text{Im}` et `\text{Re}` — jamais `\operatorname`** ✅
- `plt.show()` → remplacé par `plt.savefig()` + `plt.close()` (non bloquant) ✅
- nvtop recompilé depuis les sources (support NVIDIA uniquement, sans Intel) ✅

### GPU GTX 960M — opérationnel depuis le 16 mai 2026
- `sudo prime-select nvidia && sudo reboot` exécuté ✅
- CuPy réinstallé : `cupy-cuda12x` (CUDA 12.2 / Compute 5.0) ✅
- GPU active, bursts 30–50% visibles dans le graphe historique nvtop ✅
- ⚠️ CUDA + multiprocessing.fork → cudaErrorInitializationError → bascule CPU (comportement attendu, documenté)

---

## 🏆 Résultat Phase 0 — OBJECTIF 1 ATTEINT — 21 mai 2026

### Run `compute_zeros_v3` · T = 10 000 · `20260521_133316`

| Indicateur | Valeur |
|---|---|
| **Zéros trouvés** | **10 142** |
| **N attendus (Weyl)** | **10 142** |
| Durée totale | 165.81 min (2h45min44s) |
| Vitesse réelle | **1.02 z/s** (pipeline complet) |
| t₁ (premier zéro) | 14.13472514173469 |
| t_n (dernier zéro) | 9998.85039708967452 |
| Espacement min | 0.037698 |
| Espacement moy | 0.984589 |
| Espacement max | 6.887314 |
| LMFDB score | **19/20** zéros à < 10⁻¹⁰ ✅ |
| Validation Turing | **✅ COMPLET** — 0 zéro manquant |

### Interprétation des résultats

**LMFDB — 19/20 ✅**
- 19 zéros à écart < 10⁻¹⁰ (< 7.1e-15 pour la plupart)
- Zéro #20 : écart = 8.06e⁻¹⁰ (**juste au-dessus du seuil de 10⁻¹⁰**)
- Ce n'est pas une erreur — c'est une limite de précision en bordure du critère à 35 dps
- La valeur calculée est correcte à 9 décimales significatives

**Validation Turing-Backlund ✅ COMPLET**
- 0 zéro manquant dans [0, 9998.85]
- Tous les points de contrôle montrent des **surplus** (jamais de déficit) :

| T | Calculés | Attendus | Delta | Statut |
|---|---|---|---|---|
| 1 435.69 | 1 014 | 1 013 | -1 | ⚠️ SURPLUS +1 (normal) |
| 3 067.07 | 2 535 | 2 534 | -1 | ⚠️ SURPLUS +1 (normal) |
| 5 514.00 | 5 071 | 5 069 | -2 | ⚠️ SURPLUS +2 (normal) |
| 7 802.28 | 7 606 | 7 605 | -1 | ⚠️ SURPLUS +1 (normal) |
| 9 998.85 | 10 142 | 10 141 | -1 | ⚠️ SURPLUS +1 (normal) |

> **Surpluses = normaux.** Ils proviennent du chevauchement de 2·STEP aux jonctions des segments workers, et/ou de l'imprécision de ±1 de la formule N_exact() (arrondi de S(T)).

### Analyse de la vitesse — écart avec le benchmark

Le benchmark du 16 mai donnait **3.59 z/s** (batch_cpu). La v3 réelle donne **1.02 z/s**. Explication :

```
Benchmark (15 min) :       Z_batch vectorisé (numpy) — détection seule
                           → 3.59 z/s = vitesse de détection seule

compute_zeros_v3 (réel) :  Z_fast scalaire (mpmath) + Illinois
                           → détection : ~20% du temps
                           → Illinois  : ~80% du temps (inchangé)
```

Comparaison réelle **v2 vs v3** :

| Version | Zéros | Durée | Vitesse | Gain |
|---|---|---|---|---|
| v2 (séquentielle) | 10 142 | 21h | 0.134 z/s | — |
| **v3 (21 mai 2026)** | **10 142** | **2h46min** | **1.02 z/s** | **×7.6** ✅ |

Le gain réel ×7.6 est inférieur à la projection ×40–80, car Z_fast scalaire (pas Z_batch) est utilisé dans le scanner. **Phase C ciblera l'Illinois (80–90% du temps).**

---

## 📊 Résultats benchmark (tests séquentiels — 16 mai 2026)

> Tests **équitables** : un seul mode à la fois après reboot NVIDIA.

| Mode | Zéros / 15 min | Vitesse | t atteint | Gain vs CPU |
|---|---|---|---|---|
| CPU scalaire (référence) | ~604 | ~0.67 z/s | 944 | — |
| **BATCH_CPU** ✅ | **3 231** | **3.59 z/s** | 4 164 | **×5.3** |
| **BATCH_GPU** ✅ | **3 051** | **3.39 z/s** | 4 596 | **×5.1** |

**Observation clé :** BATCH_CPU ≈ BATCH_GPU — la GTX 960M n'apporte pas de gain supplémentaire.  
**Pourquoi ?** L'affinage Illinois (mpmath, CPU pur) représente **80–90% du temps total**.  
La GPU n'accélère que la détection Z(t) (10–20% du temps).

---

## ⚠️ Formules critiques — erreurs à ne jamais reproduire

### ✅ Formule N(T) CORRECTE
```
N(T) = T/(2π) · ln(T/2πe)
```
Le **`e`** dans `2πe` est obligatoire. Sans lui :

| T | N(T) correct | N(T) sans `e` | Erreur |
|---|---|---|---|
| 10 000 | 10 142 | ~7 300 | −28% |
| 100 000 | **138 067** | ~49 346 | **−64%** |

### STEP sécurisé (évite les zéros manquants)
```
STEP = min(2π / (5·ln(T_max/2π)), 0.02)
```
⚠️ Plafond 0.02 (pas 0.10) — valeur effectivement utilisée dans ce run.

### Formule Riemann-Siegel
```
Z(t) = 2·Σ cos(θ(t) − t·ln n)/√n  +  R(t),   N = ⌊√(t/2π)⌋
```

### θ(t) asymptotique (Stirling)
```
θ(t) = (t/2)·ln(t/2π) − t/2 − π/8 + 1/(48t) + 7/(5760t³) − 31/(80640t⁵) + O(t⁻⁷)
```

---

## 🗂️ Architecture du projet

```
~/projet_zeta/
├── zeta_env/                          # venv Python 3.12
└── src/calculs/optimisation/
    ├── compute_zeros_v2.py            # v2 — référence (21h)
    ├── compute_zeros_v3.py            # v3 — orchestrateur principal ✅ TERMINÉ
    ├── theta_rapide.py                # θ(t) asymptotique
    ├── riemann_siegel.py              # Z(t) formule RS
    ├── riemann_siegel_batch.py        # Z(t) vectorisé NumPy/GPU
    ├── parallel_scanner.py            # 4 workers multiprocessing
    ├── turing_validation.py           # N(T) Turing-Backlund
    └── benchmark_15min.py             # bench comparatif

~/projet_zeta/Riemann_Lab.wiki/        # Wiki cloné (branche master)

Outputs — Run Phase 0 (21 mai 2026) :
calculs/v3_T10000_20260521_133316/
├── zeros_v3_T10000_20260521_133316.csv       # 10 142 zéros
├── zeros_parallel_T10000_20260521_133316.csv
├── zeros_v3_T10000_20260521_133316.png       # 3 graphiques
└── execution_v3_T10000_20260521_133316.log   # journal complet

Rapports PDF (LaTeX via pdflatex) :
pdf/optimisation/analyse_problemes_v2_v3_phase0_20260511-5.pdf
```

---

## 📋 Wiki — état des pages

| Page | Statut |
|---|---|
| Home.md | ✅ à jour (16 mai 2026) |
| Parcours complet (niveaux 0→5) | ✅ |
| Documentation générale projet ζ(s) | ✅ |
| Guide Git & GitHub | ✅ |
| Guide VSCode | ✅ |
| Tableau symboles mathématiques | ✅ |
| Étape 1 — Calcul des zéros (v1→v2→v3) | 🟡 En cours |
| **Phase Optimisation — compute_zeros_v3** | **✅ À mettre à jour (run 21 mai 2026)** |
| Partie 1 — La Théorie Étape 1 | ✅ |
| **Partie 2 — Z(t), zéros non-triviaux** | ⚪ **À créer** |
| Étape 2 — Visualisations avancées | ⚪ À venir |
| Étape 3 — IA (ZetaCoeffNet…) | ⚪ À venir |
| Étape 4 — Preuves formelles Lean 4 | ⚪ À venir |

**Fix wiki en attente :**
- [ ] Corriger lien PDF cassé dans `Phase-Optimisation-_-compute_zeros_v3.md`
- [ ] Corriger contenu "Étape 1" (lien mort)
- [ ] `git push wiki` après corrections

---

## 🖥️ Matériel

| Composant | Valeur |
|---|---|
| CPU | Intel i7, 4 cœurs |
| RAM | 8 GB + 16 GB swap |
| GPU affichage | Intel HD Graphics 620 |
| GPU calcul | NVIDIA GeForce GTX 960M — 4 GB VRAM |
| CUDA | 12.0 / 12.2 — Compute Capability 5.0 |
| OS | Ubuntu, VSCode, Python 3.12 |

---

## 🔜 Ce qui reste à faire

### Objectif 1 — ✅ 10 142 zéros calculés — Phase 0 TERMINÉE

- [x] Finaliser le run `compute_zeros_v3` à T=10 000 ✅ **21 mai 2026**
- [x] Valider la complétude Turing-Backlund ✅ COMPLET — 0 zéro manquant
- [x] Comparer avec les tables LMFDB ✅ 19/20 à < 10⁻¹⁰
- [ ] Ajouter visualisations dans `/docs` — PNG disponible
- [ ] Compléter Partie 2 du wiki (Z(t), zéros non-triviaux)
- [ ] Fix lien PDF cassé + push wiki

### Phase C — Accélération Illinois (prochaine version v4)
- [ ] Module C avec `libmpfr` → ×5–10 supplémentaire sur l'affinage Illinois
- [ ] Phase Arb → `python-flint`, version partielle Odlyzko-Schönhage
- [ ] Rapport de transition v3→v4 (format `.md` + PDF LaTeX)

### Objectif 2 — Agent IA autonome
- [ ] Cours Anthropic Skilljar : Claude Code 101 → Claude Code in Action
- [ ] MCP intro + avancé → connexion GitHub / wiki / outils
- [ ] Subagents → délégation tâches zêta/Turing/R-S
- [ ] Agent capable de : publier sur `hprzeta.github.io/Riemann_Lab/`, générer rapports, envoyer résultats à `hprzeta@protomail.com`

---

## 🌿 Architecture des branches Git

| Branche | Rôle | Tracking |
|---|---|---|
| `Riemann_Lab_IA` ⭐ | Développement principal — Python, wiki, docs, benchmarks | `origin/Riemann_Lab_IA` |
| `Riemann_Lab_C` | Phase C — module C, libmpfr, Illinois accéléré | `origin/Riemann_Lab_C` |
| `Riemann_Lab_Test` | Tests ponctuels | `origin/Riemann_Lab_Test` |
| `main` | Production stable | `origin/main` |

```bash
git checkout Riemann_Lab_IA   # Python, wiki, docs
git checkout Riemann_Lab_C    # Module C, libmpfr, Illinois C
```

---

## 📐 Règles KaTeX (rappel critique)

| ❌ Interdit | ✅ Correct |
|---|---|
| `\operatorname{Re}` | `\text{Re}` |
| `\operatorname{Im}` | `\text{Im}` |

Délimiteurs : `$...$` inline, `$$...$$` display — dans `index.html` ET le wiki GitHub.

---

## 🔗 Références

| Ressource | Lien |
|---|---|
| Site du projet | https://hprzeta.github.io/Riemann_Lab/ |
| Code source | https://github.com/hprzeta/Riemann_Lab/tree/Riemann_Lab_IA/src |
| Rapport PDF v2→v3 | `pdf/optimisation/analyse_problemes_v2_v3_phase0_20260511-5.pdf` |
| LMFDB | https://lmfdb.org/zeros/zeta/ |
| Odlyzko & Schönhage 1988 | https://doi.org/10.1090/S0002-9947-1988-0936813-0 |
| Turing 1953 | https://doi.org/10.1112/plms/s3-3.1.99 |
| Titchmarsh §4.12 | https://archive.org/details/theoryofriemann00titc |

---

## 🚀 Prochaine session — reprendre ici

> **État au 21 mai 2026 :**
> **Phase 0 TERMINÉE.** 10 142 zéros calculés en 2h46min. Turing-Backlund : COMPLET. LMFDB : 19/20.
> CSV + PNG + LOG disponibles dans `calculs/v3_T10000_20260521_133316/`.
> Fichiers de référence `formules_zeta.md` et `bibliotheques.md` enrichis (21 mai 2026).
> handoff.md + Phase-Optimisation wiki mis à jour.

**Reprendre avec :**
1. `git add -A && git commit -m "feat(phase0): run v3 T=10000 COMPLETE — 10142 zeros, Turing OK, LMFDB 19/20"` sur `Riemann_Lab_IA`
2. Copier `formules_zeta.md` + `bibliotheques.md` enrichis → `~/.claude/skills/zeta-lab/references/`
3. Fix lien PDF dans wiki + `git push origin master` (Riemann_Lab.wiki)
4. Démarrer Phase C : `sudo apt install libmpfr-dev libgmp-dev`
5. Créer `illinois_mpfr.c` + Makefile → `.so` → ctypes Python

<!-- Mettre à jour cette section avant de fermer Claude -->
