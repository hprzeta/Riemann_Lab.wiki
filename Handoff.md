# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **12 juin 2026**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_C`

**Dernière action accomplie :** v9 implémentée, validée T=10k, run T=100k en cours.
- `brent_mpfr.c` : Brent IQI+sécante+bissection, ordre ~1.84, 2-phases 64→80 bits
- Benchmark : ×1.78 ms/appel vs Illinois (100 zéros [1000,50000])
- T=10k v9 : 10 142 zéros, 16.6 s, 609 z/s, Turing COMPLET, LMFDB 19/20 ✅
- Commit `1c8c0ab` sur Riemann_Lab_C · wiki `778588e`

**Run T=100k v9 en cours :**
```
PID : 43732
Log : logs/run_T100000_v9_20260612_114119.log
Lancé : 12 juin 2026, 11h41
Estimé fin : ~12h45 (sans turbo, ~60 min)
```

**Prochaine action prioritaire :**
> Attendre fin run T=100k v9 — lire résultats (0 manquant, Turing COMPLET).
> Mettre à jour Handoff.md + STACK.md avec la durée réelle.
> Décider v10 selon le gain mesuré.

---

## 🏁 État du calcul

### T = 100 000 (v7 — référence avec turbo)

| Indicateur | Valeur |
|---|---|
| Version | **v7** — commit `8637098` |
| Zéros | **138 069 / 138 069** · 0 manquant |
| Durée | **30.9 min** · **74.49 z/s** (avec turbo) |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |

### T = 100 000 (v8 — sans turbo, 12 juin 2026)

| Indicateur | Valeur |
|---|---|
| Version | **v8** (`prec_fast=64, prec_full=80`) |
| Zéros | **138 069** · 0 manquant |
| Durée | **50.5 min** · **45.6 z/s** (sans turbo) |
| Turing | **COMPLET** · Validé ✅ |

### T = 10 000 (v9 — validée 12 juin 2026)

| Indicateur | Valeur |
|---|---|
| Version | **v9** (`brent_refine_adaptive`, ITER_SWITCH=3) |
| Zéros | **10 142** · 0 manquant |
| Durée | **16.6 s** · **609 z/s** |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |
| brent_C % | 98.6% |

### T = 100 000 (v9 — en cours)

| Indicateur | Valeur |
|---|---|
| PID | 43732 |
| Log | `logs/run_T100000_v9_20260612_114119.log` |
| Statut | **EN COURS** |

---

## 📊 Progression des versions — T = 100 000

| Ver. | Temps | Gain | Algorithme clé | Note |
|---|---|---|---|---|
| v7 | 30.9 min | ×4.2 vs v6 | illinois_refine_adaptive | prec=64 bits → SIMD ×16 · avec turbo |
| v8 | 50.5 min | — | illinois_refine_bench (64→80) | sans turbo (sudo issue) |
| **v9** | **en cours** | **×1.78 bench** | **brent_refine_adaptive** | **ordre ~1.84 · sans turbo** |

> Comparaison v8↔v9 valide uniquement avec les mêmes conditions (turbo identique).

**Gain global v1 → v9 estimé : ×6 300**

---

## 🔬 Découverte v9

1. **Benchmark_v8.py était biaisé** : mesurait t ∈ [1000, 3000] → 0.416 ms/appel.
   Mesure correcte [1000, 100000] : **128.9 ms/appel** (croît avec N_full = ⌊√(t/2π)⌋).

2. **Brent ×1.78 sur benchmark** mais +3% seulement sur T=10k — car à petit T, N_full est
   petit et le coût par itération est faible. Le gain sera plus visible à T=100k (grands t).

3. **Précision RS** : erreur intrinsèque O(t^{-3/4}) — limite la convergence de Brent et Illinois
   de la même façon. Pour t < 300 : mpmath fallback (1.4% des zéros).

Analyse complète : `analyse_problemes_v8_v9.md`

---

## 📄 Site GitHub Pages — état

URL : `https://hprzeta.github.io/Riemann_Lab/`

> **À faire après run T=100k v9 :** mettre à jour `index.html` avec les nouveaux chiffres v9.

---

## 🗂️ Fichiers récemment modifiés

| Fichier | Branche | Action |
|---|---|---|
| `src/calculs/optimisation/c_modules/brent_mpfr.c` | `Riemann_Lab_C` | **NOUVEAU** — Brent 2-phases |
| `src/calculs/optimisation/c_modules/Makefile` | `Riemann_Lab_C` | brent_mpfr.c ajouté |
| `src/calculs/optimisation/c_modules/illinois_mpfr.so` | `Riemann_Lab_C` | Recompilé avec brent |
| `src/calculs/optimisation/compute_zeros_v9.py` | `Riemann_Lab_C` | **NOUVEAU** — v9 Brent |
| `src/calculs/optimisation/benchmark_methodes.py` | `Riemann_Lab_C` | **NOUVEAU** — benchmark complet |
| `src/calculs/optimisation/test_brent.py` | `Riemann_Lab_C` | **NOUVEAU** — tests unitaires |
| `analyse_problemes_v8_v9.md` | wiki `master` | Analyse benchmark + go/no-go |
| `STACK.md` | wiki `master` | Ligne v9 ajoutée |
| `JOURNAL.md` | wiki `master` | Entrée 12 juin |

---

## 🔜 Prochaines étapes

| Priorité | Tâche | Branche |
|---|---|---|
| 1 ⭐ | Lire résultats run T=100k v9 (zéros, durée, z/s) + update Handoff | `Riemann_Lab_C` |
| 2 | Update STACK.md + index.html avec durée réelle v9 | `Riemann_Lab_IA` |
| 3 | Décider v10 : fix sudoers + turbo + re-bench v9 OU Arb acb_dirichlet | discussion |
| 4 | Wiki — Partie 2 (Z(t), zéros non-triviaux) | `Riemann_Lab_IA` |
| 5 | Fix lien PDF cassé dans `Phase-Optimisation-compute_zeros_v3.md` | wiki `master` |

---

## ⚠️ Contraintes actives

- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas chercher à l'utiliser
- `STEP = 0.010` fixe dans v6/v7/v8/v9 — ne pas augmenter
- Sudoers zeta_turbo à reconfigurer (`/etc/sudoers.d/zeta_turbo` a été créé mais ne fonctionne pas encore)
- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant

---

*Handoff.md · 12 juin 2026 matin · session v9 Brent — run T=100k en cours · ~100 lignes*
