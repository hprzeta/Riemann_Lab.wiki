# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **11 juin 2026**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_C`

**Dernière action accomplie :** v8 implémentée et validée.
- Benchmark : `prec_full=80 bits` optimal (×1.06), W=8 contre-productif → **plancher hardware atteint**
- `compute_zeros_v8.py` : prec_fast=64 / prec_full=80, testé T=10 000 → PASS ✅
- Docs wiki mis à jour : Formules_zeta §24, STACK, analyse_v7_v8, Etape-1

**Prochaine action prioritaire :**
> Décider de v9 : CPU upgrade (W=8 réel → ×2, ~15 min) ou algorithme (Arb acb_dirichlet).
> Ou lancer run T=100 000 v8 pour mesurer le vrai gain (estimé ~29 min).
> Voir `analyse_problemes_v7_v8.md` §7.

---

## 🏁 État du calcul

### T = 100 000 (v7 — référence validée)

| Indicateur | Valeur |
|---|---|
| Version | **v7** (`prec_fast=64, prec_full=116`) — commit `8637098` |
| Zéros calculés | **138 069 / 138 069** · 0 manquant |
| Durée totale | **30.9 min** · **74.49 z/s** |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |

### T = 10 000 (v8 — test de validation)

| Indicateur | Valeur |
|---|---|
| Version | **v8** (`prec_fast=64, prec_full=80`) — 11 juin 2026 |
| Zéros calculés | **10 142** · 0 manquant |
| Durée | **17.2 s** · **591 z/s** |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |
| Statut | **VALIDÉE — go pour T=100 000** |

---

## 📊 Progression des versions — T = 100 000

| Ver. | Temps | Gain | Algorithme clé | Note |
|---|---|---|---|---|
| v6 | ~130 min | — | scan_arb.c Z_double | STEP=0.010 gap-safe GUE · 0 manquant |
| v7 | 30.9 min | ×4.2 vs v6 | illinois_refine_adaptive | prec=64 bits → 1 limb → SIMD ×16 |
| **v8** | **~29 min** | **×1.06 vs v7** | illinois_refine_bench | prec_full=80 bits — plancher hardware |

> Rappel T=10 000 : v4.1+Arb — 2.60 min · ×484 vs v1 · commit `50837f7`

**Gain global v1 → v8 : ×5 628** (21h → ~29 min à T=100k)

---

## 🔬 Découverte clé v7

L'hypothèse "réduire N_termes/4 → ×4.6" était **fausse** (invalide les signes Z_rs).
Le vrai levier : **prec_fast = 64 bits** → 1 limbe mpfr → SIMD AVX2 automatique.

```
prec ≤ 64 bits → 1 limb → SIMD → ×10–20 plus rapide (phase 1 illinois_refine_adaptive)
prec = 116 bits → convergence finale (phase 2) → précision 10⁻¹²
```

Analyse complète : `analyse_problemes_v6_v7.md`

---

## 📄 Site GitHub Pages — état

URL : `https://hprzeta.github.io/Riemann_Lab/`
Commit site : `9dc0d23` sur `Riemann_Lab_IA` (11 juin 2026)

| Section | Contenu |
|---|---|
| Badge haut | 138 069 zéros validés |
| Tableau progression | V1 → V7 (grille 7 colonnes) |
| Stats footer | ×5 292 · 30.9 min · 74.49 z/s |
| Pavé COMMIT | 8637098 |
| Section Découverte v7 | hypothèse N_termes ✗ / prec 64 bits ✓ |
| Animations v7 | `animation_prec_mpfr.html` · `animation_illinois_adaptatif.html` |

---

## 🗂️ Fichiers récemment modifiés

| Fichier | Branche | Action |
|---|---|---|
| `src/calculs/optimisation/compute_zeros_v7.py` | `Riemann_Lab_C` | prec_full=80 bits (test intermédiaire) |
| `src/calculs/optimisation/compute_zeros_v8.py` | `Riemann_Lab_C` | **v8 validée** — prec_fast=64, prec_full=80 |
| `src/calculs/optimisation/c_modules/illinois_mpfr.c` | `Riemann_Lab_C` | `illinois_refine_bench` ajoutée |
| `src/calculs/optimisation/benchmark_v8.py` | `Riemann_Lab_C` | benchmark prec+workers |
| `analyse_problemes_v7_v8.md` | wiki `master` | Analyse benchmark v8, plancher hardware |
| `Formules_zeta.md` §24 | wiki `master` | Benchmark v8 — résultats mesurés |
| `Etape-1-Calcul-des-zéros-non-triviaux.md` | wiki `master` | v6/v7/v8 ajoutés |

---

## 🔜 Prochaines étapes

| Priorité | Tâche | Branche |
|---|---|---|
| 1 ⭐ | Run T=100 000 v8 — mesurer le vrai gain (estimé ~29 min) | `Riemann_Lab_C` |
| 2 | Décider v9 : CPU upgrade (×2) ou Arb `acb_dirichlet_hardy_z` | discussion |
| 3 | Wiki — Partie 2 (Z(t), zéros non-triviaux) | `Riemann_Lab_IA` |
| 4 | Fix lien PDF cassé dans `Phase-Optimisation-compute_zeros_v3.md` | wiki `master` |

---

## ⚠️ Contraintes actives

- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas chercher à l'utiliser
- `STEP = 0.010` fixe dans v6/v7 — ne pas augmenter (risque zéros manquants GUE)
- Runs longs : utiliser `zeta-run` (turbo on/off) — jamais `python compute_zeros_*.py` direct
- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant

---

*Handoff.md · 11 juin 2026 soir · session v8 validée + plancher hardware · ~100 lignes*
