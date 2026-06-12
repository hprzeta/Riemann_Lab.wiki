# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **12 juin 2026 fin de soirée**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_C`

**Dernière action accomplie :** run T=100k v10 (W=8) terminé et validé.
- **138 069 zéros · 23.7 min · 97.08 z/s · Turing COMPLET · LMFDB 19/20**
- Gain v10 vs v9 : **×1.12** (W=8 vs W=4, même turbo) — meilleur que benchmark v8 (×0.99)
- Explication gain : Brent grand t coûteux (~64 ms/appel) dilue l'overhead HT du context-switch
- T=10k v10 validé : 10 142 zéros · 16.2s · 624 z/s ✅
- commit `c9fad76` sur Riemann_Lab_C

**Prochaine action prioritaire :**
> v11 : cache (fa,fb) scan→Brent (×1.1–1.3 estimé) OU Arb `acb_dirichlet_hardy_z` pour la détection.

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

### T = 100 000 (v9 — sans turbo, 12 juin 2026 matin)

| Indicateur | Valeur |
|---|---|
| Version | **v9** (`brent_refine_adaptive`, ITER_SWITCH=3) |
| Zéros | **138 069 / 138 069** · 0 manquant |
| Durée | **28.0 min** · **82.15 z/s** (sans turbo propre) |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |
| brent_C % | 99.9% (137 934/138 069) |
| Gain vs v8 | **×1.80** (conditions identiques — sans turbo) |
| Log | `logs/run_T100000_v9_20260612_114119.log` |

### T = 100 000 (v9 — avec turbo, 12 juin 2026 soir)

| Indicateur | Valeur |
|---|---|
| Version | **v9** (`brent_refine_adaptive`) + turbo ✅ |
| Zéros | **138 069 / 138 069** · 0 manquant |
| Durée | **26.6 min** (1 597 s) · 86.5 z/s |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |
| Gain turbo v9 | ×1.05 (swappiness déjà à 10 → gain CPU seul) |
| Log | `logs/run_T100k_v9_turbo_20260612_144428.log` |

### T = 100 000 (v10 — W=8 + turbo, 12 juin 2026 fin de soirée)

| Indicateur | Valeur |
|---|---|
| Version | **v10** (W=8 forcé) + turbo ✅ |
| Zéros | **138 069 / 138 069** · 0 manquant |
| Durée | **23.7 min** (1 422 s) · **97.08 z/s** |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |
| Gain v10 vs v9 | **×1.12** (26.6 → 23.7 min) |
| brent_C ms/appel | 64.09 ms (cumulé 8W) |
| Log | `logs/run_T100k_v10_*.log` |

---

## 📊 Progression des versions — T = 100 000

| Ver. | Temps | Gain | Algorithme clé | Note |
|---|---|---|---|---|
| v7 | 30.9 min | ×4.2 vs v6 | illinois_refine_adaptive | prec=64 bits → SIMD ×16 · avec turbo |
| v8 | 50.5 min | — | illinois_refine_bench (64→80) | sans turbo |
| v9 | 28.0 min | ×1.80 vs v8 | brent_refine_adaptive | sans turbo |
| v9+turbo | 26.6 min | ×1.05 vs v9 | brent + turbo | gain turbo faible |
| **v10+turbo** | **23.7 min** | **×1.12 vs v9** | **W=8 forcé + turbo** | **Brent grand t dilue overhead HT** |

> Gain W=8 : ×1.12 (vs ×0.99 benchmark v8 Illinois). Brent grand t (~64 ms/appel) dilue l'overhead HT.

**Gain global v1 → v9 mesuré (sans turbo) : ×4 300** (21h → 28 min)
**Gain global v1 → v10 avec turbo : ×5 040** (21h → 23.7 min)

---

## 🔬 Découverte v9

1. **Benchmark_v8.py était biaisé** : mesurait t ∈ [1000, 3000] → 0.416 ms/appel.
   Mesure correcte [1000, 100000] : **128.9 ms/appel** (croît avec N_full = ⌊√(t/2π)⌋).

2. **Brent ×1.80 sur T=100k** (×1.78 benchmark) — gain plus marqué à grand T car N_full élevé
   → plus d'itérations économisées par la convergence d'ordre ~1.84 de Brent vs 1.44 d'Illinois.

3. **Précision RS** : erreur intrinsèque O(t^{-3/4}) — limite la convergence de Brent et Illinois
   de la même façon. Pour t < 300 : mpmath fallback (0.1% des zéros).

Analyse complète : `analyse_problemes_v8_v9.md`

---

## 📄 Site GitHub Pages — état

URL : `https://hprzeta.github.io/Riemann_Lab/`

`index.html` mis à jour v10 : 23.7 min · 97.08 z/s · ×5 040 · ✅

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
| `pdf/optimisation/analyse_v6_v7.pdf` | local | Recompilé lualatex |
| `pdf/optimisation/analyse_v8_v9.pdf` | local | Généré depuis wiki md |
| `docs/pdf/analyse_v6_v7.pdf` | `Riemann_Lab_IA` | **NOUVEAU** — commit `f547001` |
| `docs/pdf/analyse_v8_v9.pdf` | `Riemann_Lab_IA` | **NOUVEAU** — commit `f547001` |
| sync `IA → main` | `main` | merge commit `29d3ecb` |
| sync `IA → C` | `Riemann_Lab_C` | merge commit `002f57b` |
| sync `IA → Test` | `Riemann_Lab_Test` | merge commit `deb3b33` |

---

## 🔜 Prochaines étapes

| Priorité | Tâche | Branche |
|---|---|---|
| 1 ⭐ | v11 — cache (fa,fb) scan→Brent (×1.1–1.3 estimé) | `Riemann_Lab_C` |
| 2 | v11 alt — Arb `acb_dirichlet_hardy_z` pour détection (×27 vs mpmath, mais 0.7% du temps) | discussion |
| 3 | Wiki — Partie 2 (Z(t), zéros non-triviaux) | `Riemann_Lab_IA` |
| 4 | ~~Fix lien PDF cassé dans `Phase-Optimisation-compute_zeros_v3.md`~~ | ✅ commit `a628e7e` |

---

## ⚠️ Contraintes actives

- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas chercher à l'utiliser
- `STEP = 0.010` fixe dans v6/v7/v8/v9/v10 — ne pas augmenter
- Sudoers zeta_turbo ✅ fonctionnel depuis 12 juin 2026
- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant

---

*Handoff.md · 12 juin 2026 fin de soirée · v10 T=100k validée — 23.7 min · 97.08 z/s · ×5040 cumulé · docs/pdf ajoutés + 4 branches sync · ~117 lignes*
