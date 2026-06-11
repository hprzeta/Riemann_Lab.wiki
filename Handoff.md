# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **11 juin 2026**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_C`

**Dernière action accomplie :** Site GitHub Pages mis à jour avec les performances v6 + v7.
Commit `9dc0d23` sur `Riemann_Lab_IA`, mergé dans `main`, vérifié sur
`https://hprzeta.github.io/Riemann_Lab/` — tous les points de contrôle passent.

**Prochaine action prioritaire :**
> Benchmarker `prec_fast` — tester v8 avec différentes valeurs de précision
> (32, 48, 64, 80 bits) pour identifier l'optimum vitesse/fiabilité.
> Voir `analyse_problemes_v6_v7.md` §Options v8 A/B.

---

## 🏁 État du calcul — T = 100 000

| Indicateur | Valeur |
|---|---|
| Version active | **v7** (`illinois_refine_adaptive`) |
| Commit | `8637098` — `Riemann_Lab_C` |
| Zéros calculés | **138 069 / 138 069** |
| Zéros manquants | **0** |
| Durée totale | **30.9 min** |
| Vitesse moyenne | **74.49 z/s** |
| Turing | **COMPLET** |
| LMFDB (19/20) | ✅ |

---

## 📊 Progression des versions — T = 100 000

| Ver. | Temps | Gain | Algorithme clé | Note |
|---|---|---|---|---|
| v6 | ~130 min | — | scan_arb.c Z_double | STEP=0.010 gap-safe GUE · 0 manquant |
| **v7** | **30.9 min** | **×4.2 vs v6** | illinois_refine_adaptive | prec=64 bits → 1 limb → SIMD ×16 |

> Rappel T=10 000 : v4.1+Arb — 2.60 min · ×484 vs v1 · commit `50837f7`

**Gain global v1 → v7 : ×5 292** (21h → 30.9 min à T=100k)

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
| `src/calculs/optimisation/compute_zeros_v7.py` | `Riemann_Lab_C` | `illinois_refine_adaptive` — 2-phases 64→116 bits |
| `src/calculs/optimisation/c_modules/illinois_mpfr.c` | `Riemann_Lab_C` | `prec_fast` paramètre + bascule adaptative |
| `docs/index.html` | `Riemann_Lab_IA` | Site v6+v7 — commit `9dc0d23` |
| `analyse_problemes_v6_v7.md` | wiki `master` | Analyse complète v6→v7, benchmarks, options v8 |
| `maths_v7_ntermes_adaptatif.md` | wiki `master` | Fondements mathématiques N_termes adaptatif |

---

## 🔜 Prochaines étapes

| Priorité | Tâche | Branche |
|---|---|---|
| 1 ⭐ | Benchmark `prec_fast` : 32/48/64/80 bits — trouver l'optimum | `Riemann_Lab_C` |
| 2 | v8 option A : W=8 workers (parallélisme horizontal) | `Riemann_Lab_C` |
| 3 | v8 option B : `prec_fast` variable selon t (plus bas pour t grand) | `Riemann_Lab_C` |
| 4 | Wiki — Partie 2 (Z(t), zéros non-triviaux) | `Riemann_Lab_IA` |
| 5 | Fix lien PDF cassé dans `Phase-Optimisation-compute_zeros_v3.md` | wiki `master` |

---

## ⚠️ Contraintes actives

- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas chercher à l'utiliser
- `STEP = 0.010` fixe dans v6/v7 — ne pas augmenter (risque zéros manquants GUE)
- Runs longs : utiliser `zeta-run` (turbo on/off) — jamais `python compute_zeros_*.py` direct
- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant

---

*Handoff.md · 11 juin 2026 · session site v7 · ~90 lignes*
