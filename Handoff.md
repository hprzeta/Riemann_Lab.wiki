# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **13 juin 2026 — v12 hybride validée**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_IA`

**Dernière action accomplie :** v12 hybride Illinois Z_rs+Newton-Arb validée — ×16.9 vs v12 pure-Arb.
- **T=10k : 10 142 zéros · 25.8 s · 392 z/s · LMFDB 20/20 · Turing COMPLET** ✅
- commit `956fba5` sur Riemann_Lab_IA (illinois_arb.c + compute_zeros_v12.py)
- Diagnostic clé : `arb_fpwrap_cdouble_hardy_z` est adaptatif → 3.5 ms à t=10k (pas 0.038 ms)
- Solution : Illinois Z_rs_double_arb (phase 1, 0.015 ms) + 2 Newton Z_arb (phase 2, 7 ms) = 14 ms/zéro

**Prochaine action prioritaire :**
> Lancer T=100k avec turbo (via `zeta-run 100000`) pour valider la vitesse cible 3–5 min.
> Objectif ×5–8 vs v10 (23.7 min) → estimé 3–6 min.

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
| **v12 hybride** | **estimé 3–6 min** | **estimé ×4–8** | **Illinois Z_rs + 2 Newton Arb** | **T=10k : 392 z/s validé** |

> Gain W=8 : ×1.12 (vs ×0.99 benchmark v8 Illinois). Brent grand t (~64 ms/appel) dilue l'overhead HT.
> v12 hybride : arb_fpwrap adaptatif → Z_rs (rapide) + Newton (précis). À confirmer sur T=100k.

**Gain global v1 → v9 mesuré (sans turbo) : ×4 300** (21h → 28 min)
**Gain global v1 → v10 avec turbo : ×5 040** (21h → 23.7 min)
**Gain global v1 → v12 estimé : ×20 000+** (à confirmer T=100k)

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
| `src/calculs/optimisation/c_modules/illinois_arb.c` | `Riemann_Lab_IA` | **MODIFIÉ** — hybride Z_rs+Newton |
| `src/calculs/optimisation/c_modules/illinois_arb.so` | `Riemann_Lab_IA` | Recompilé hybride |
| `src/calculs/optimisation/compute_zeros_v12.py` | `Riemann_Lab_IA` | chemin mpmath_petit_t (t<200) |
| `src/calculs/optimisation/c_modules/brent_mpfr.c` | `Riemann_Lab_C` | **NOUVEAU** — Brent 2-phases |
| `src/calculs/optimisation/c_modules/Makefile` | `Riemann_Lab_C` | brent_mpfr.c ajouté |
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

## 🔬 Analyse v12 — diagnostic et solution (13 juin 2026)

### Diagnostic du biais arb_fpwrap

`arb_fpwrap_cdouble_hardy_z` est **adaptatif** : Arb augmente automatiquement sa précision interne
quand t croît (certificat d'erreur plus coûteux). Benchmark mesuré :

| t | arb_hardy_z | Z_rs_double | ratio |
|---|---|---|---|
| 100 | 0.21 ms | 0.006 ms | ×36 |
| 10 000 | 3.6 ms | 0.015 ms | ×236 |
| 100 000 | 3.7 ms | 0.038 ms | ×97 |

→ Le 0.038 ms/appel du commit était mesuré à t ≈ 14 uniquement.

### Solution hybride (commit 956fba5)

Illinois pur Z_arb : 272 ms/zéro cumulé (34 ms mur) → 23 z/s.

Stratégie retenue dans `illinois_refine_arb` (illinois_arb.c) :
1. **Phase 1 — Illinois Z_rs_double_arb** (C0+C1, 0.015 ms/appel) → bracket à 1e-6
   - Biais RS = O(t^{-5/4}) ~ 1e-5 à t=10000 → pseudo-zéro décalé du vrai de ~1e-5
2. **Phase 2 — 2 Newton steps avec Z_arb** (3.5 ms/appel)
   - Dérivée Z' via Z_rs_double_arb (biais RS s'annule dans la différence numérique)
   - Erreur résiduelle < 2e-11 pour t ≥ 200 (validé sur 50 brackets)
3. **Fallback** Illinois Z_arb (15 iter) si Za·Zb ≥ 0 avec Z_rs (rare, t < 200)

Petits t (t < 200, ~1% des zéros) : `mpmath_petit_t` dans compute_zeros_v12.py.

### Résultats T=10k

| Indicateur | v12 pure-Arb | v12 hybride | gain |
|---|---|---|---|
| Durée | 436 s (7.3 min) | **25.8 s (0.4 min)** | **×16.9** |
| Vitesse | 23 z/s | **392 z/s** | **×16.9** |
| arb_C ms/appel | 272 ms | 14 ms | ×19 |
| LMFDB | 20/20 ✅ | 20/20 ✅ | = |
| Turing | COMPLET ✅ | COMPLET ✅ | = |

---

## ⚠️ Contraintes actives

- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas chercher à l'utiliser
- `STEP = 0.010` fixe dans v6/v7/v8/v9/v10 — ne pas augmenter
- Sudoers zeta_turbo ✅ fonctionnel depuis 12 juin 2026
- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant

---

*Handoff.md · 13 juin 2026 · v12 hybride validée T=10k (392 z/s ×16.9) · prochain : run T=100k avec turbo · ~150 lignes*
