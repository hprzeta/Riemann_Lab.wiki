# Handoff — État courant Riemann_Lab
> ⭐ **Fichier à lire en PREMIER à chaque reprise de session.**
> Ne contient **que l'état courant**. L'historique daté est dans `JOURNAL.md`.
> Mis à jour : **9 juin 2026** — arb_wrapper ×27 + documentation session

---

## ⭐ REPRENDRE ICI

**Branche active :** `Riemann_Lab_IA` (docs/animations) · `Riemann_Lab_C` (calculs)

**État :** Session documentation 9 juin — arb_wrapper intégré + 6 tâches doc complètes.
- *Calculs* : `arb_wrapper.py` intégré dans `compute_zeros_v4_1.py` (commit `b563db2`, C). Fallbacks `mpmath.siegelz` → `arb_hardy_z` (×27). `.gitignore` corrigé sur Riemann_Lab_C.
- *Benchmark* : speedup Arb mesuré ×27 (0.77 ms vs 21.13 ms). `src/benchmark/affinage_arb.py` commité `074aef0`.
- *Wiki* : §18 Formules (benchmark Arb), §12 Biblio (VALIDÉ ×27), STACK (progression v1→v5). Commit `f9e7061` master.
- *Skill* : `phase-c-illinois/SKILL.md` — section "Mur de latence RÉSOLU" ajoutée. Commit `8358cdb` C.
- *index.html* : section PROGRESSION V1→V5 (5 cartes + tableau + 3 métriques). Commit `89ad1c4` IA → `7932e15` main.
- **Prochain run : T=100 000 (~5 h) — PAS encore lancé.**

### Commandes de reprise

```bash
cd ~/projet_zeta
source zeta_env/bin/activate
export PYTHONPATH="${PYTHONPATH}:${HOME}/projet_zeta/src"

# Pour les animations / docs :
git checkout Riemann_Lab_IA

# Pour les calculs (compute_zeros_v4_1.py) :
git checkout Riemann_Lab_C
```

---

## Situation actuelle — Phase C + Arb

### Derniers résultats validés

| Run | Zéros | Vitesse | Turing | LMFDB | illinois_C |
|---|---|---|---|---|---|
| T=300 | 138/138 | ~1.9 z/s | COMPLET | 19/20 | 0 % (normal, t<300) |
| T=1000 | 649/649 | **16.15 z/s** | COMPLET | 19/20 | 78.7 % |
| T=10 000 | 10 141 | **18.65 z/s** | COMPLET | 19/20 | **98.6 %** |

> **Zéro #20 stable :** γ₂₀ donne un écart de 8.06×10⁻¹⁰ dans tous les runs — cas limite
> reproductible, non un bug (croisement plat, §5.6 + §22 de Formules_zeta.md).

### Commits clés (Riemann_Lab_C)

| Commit | Description |
|---|---|
| `581e34d` | feat(phase-C) : Option B — illinois_refine (fa/fb depuis Python) |
| `074aef0` | feat(bench) : affinage_arb.py — speedup Arb ×27 mesuré |
| `b563db2` | feat(arb) : arb_wrapper.py + compute_zeros_v4_1 fallbacks → arb_hardy_z |
| `8358cdb` | docs(skill) : SKILL.md — Mur de latence RÉSOLU ×27 |

### Fichiers produits (non commités — dossiers de calculs)

```
src/calculs/optimisation/calculs/v4_1_T1000_20260603_225629/   ← 649 zéros
src/calculs/optimisation/calculs/v4_1_T10000_20260603_225948/  ← 10 141 zéros ⭐
```

---

## Goulot résiduel — illinois_C O(√t)

| Plage t | ms/appel illinois_C |
|---|---|
| [300, 500] | ~58.9 ms |
| [7 500, 10 000] | ~159 ms |
| [~20 000] | ~255 ms (extrapolé) |

Extrapolation T=100 000 : ~540 ms/appel → **~5 h** avec 4 workers (~138 067 zéros).
Le goulot est `illinois_refine` C (chemin principal), **pas** les fallbacks Arb.
Les fallbacks (1.4 % du total) sont maintenant ×27 plus rapides — impact marginal.
Analyse complète : §20 de `Formules_zeta.md`.

---

## Prochaines actions (par priorité)

### 1. ▶️ Run T=100 000 (run de nuit)

```bash
# Estimation : ~5 h (4 workers, goulot O(√t) sur illinois_C)
cd ~/projet_zeta/src/calculs/optimisation
python compute_zeros_v4_1.py
# Entrer T_MAX = 100000 au prompt
```

**Avant de lancer :** vérifier `arb_wrapper` actif au démarrage (`info_backend()` affiché).

### 2. Envisager compute_zeros_v5 avec Arb comme méthode principale

Arb validé ×27 sur les fallbacks. Levier suivant : remplacer `illinois_refine` C/libmpfr
par `arb_fpwrap_cdouble_hardy_z` dans la **boucle principale** (pas seulement les fallbacks).
Voir §12 de `Bibliotheques.md` + §18 de `Formules_zeta.md`.

### 3. Aligner .gitignore sur Riemann_Lab_IA

Sur `Riemann_Lab_C` : règle corrigée (`/calculs/` + `src/calculs/optimisation/calculs/`).
Sur `Riemann_Lab_IA` : ancienne règle `calculs/` toujours présente → à merger.

---

## Skills versionnés

| Skill | Version | Branches |
|---|---|---|
| `phase-c-illinois` | v0.3.0 + mur latence RÉSOLU | C ✅ IA ✅ Test ✅ main ✅ |
| `riemann-code-review` | — | C ✅ IA ✅ Test ✅ main ✅ |
| `riemann-lab` | — | C ✅ IA ✅ Test ✅ main ✅ |
| `riemann-security-review` | — | C ✅ IA ✅ Test ✅ main ✅ |

---

## Animations interactives — session 6 juin 2026

Six fichiers HTML dans `docs/`, dark theme KaTeX + canvas + sliders, vérifiés Playwright.

| Fichier | Contenu pédagogique | Commits |
|---|---|---|
| `animation_theta.html` | def. Γ, Stirling, eq. fonctionnelle, Backlund, table 10 zéros | `411111d` IA |
| `animation_series_dirichlet.html` | Σ1/nˢ, 3 régimes σ, frontière σ=1, série η | `7363241` IA |
| `animation_produit_eulerien.html` | Π(1−p⁻ˢ)⁻¹, preuve ∞ premiers, Hadamard | `7363241` IA |
| `animation_plan_complexe.html` | Heatmap \|ζ(σ+it)\| (80×110), pôle, zéros LMFDB | `7363241` IA |
| `animation_gamma.html` | Γ(x) Lanczos, pôles, réflexion, lien ξ(s) | `7363241` IA |
| `animation_distribution_zeros.html` | N(T) von Mangoldt, GUE (Wigner-Dyson) | `7363241` IA |

**index.html** : 6 pavés animations + 5 cartes cours + section PROGRESSION V1→V5 (`89ad1c4`).

---

## Documentation enrichie (sessions 3–9 juin 2026)

| Fichier | Sections ajoutées | Commit |
|---|---|---|
| `Formules_zeta.md` | §19–21 illinois, goulot, workers | `11cc5b2` wiki |
| `Formules_zeta.md` | §22 Vérif B — synthèse | `fb36c42` wiki |
| `Formules_zeta.md` | **§18 Benchmark Arb ×27** (0.77 ms, erreur < 2.2e-16) | `f9e7061` wiki |
| `Bibliotheques.md` | §13 workprec vs fp, §14 ctypes post-fork | `11cc5b2` wiki |
| `Bibliotheques.md` | §15 chrono_phases.py — profileur 3+1 phases | `fb36c42` wiki |
| `Bibliotheques.md` | **§12 mis à jour — VALIDÉ ×27** (tableau paramètres + pattern) | `f9e7061` wiki |
| `STACK.md` | **Progression v1→v5** (×1 260, ~1 min vs 21h) | `f9e7061` wiki |
| `docs/index.html` | Section PROGRESSION V1→V5 HTML | `89ad1c4` IA |
| `ia_prompts_riemann_lab_complet.md` | Session 2026-06-09 résultats + prompt consolidé | `89ad1c4` IA |

---

## Rappels techniques (ne pas reproduire les bugs connus)

| Règle | Source |
|---|---|
| Post-fork obligatoire pour `illinois_mpfr.so` | §14 Bibliotheques.md |
| `fa/fb` depuis Python, pas recalculés en C | §19 Formules_zeta.md |
| `T_SEUIL_ILLINOIS_C = 300.0` — dessous : arb_hardy_z + mpmath.findroot | CLAUDE.md racine |
| `tol = 1e-12` à 35 dps — jamais `1e-20` | §6.2 Formules_zeta.md |
| `plt.savefig()` + `plt.close()` — jamais `plt.show()` | CLAUDE.md global |
| Valider tout changement de dps sur t ≈ 9900, pas T=1000 | §6.5.3 Formules_zeta.md |
| Illinois_C pur : erreur position ~1e-4 à 1e-2 (pas LMFDB) | §22 Formules_zeta.md |
| `arb_wrapper.py` ignoré par `.gitignore` → corrigé sur C, pas encore sur IA | session 9 juin |

---

## État des branches (9 juin 2026)

| Branche | Dernier commit | Note |
|---|---|---|
| `main` | `7932e15` | merge IA→main — PROGRESSION V1→V5 ✅ |
| `Riemann_Lab_IA` | `89ad1c4` | feat(index): progression V1→V5 + prompts ✅ |
| `Riemann_Lab_C` | `8358cdb` | docs(skill): mur de latence RÉSOLU ×27 ✅ |
| `Riemann_Lab_Test` | `8090d5e` | merge main→Test — logo PNG (non mis à jour) |
| wiki `master` | `f9e7061` | benchmark Arb ×27 — §18 Formules, §12 Biblio, STACK ✅ |

> ⚠️ `Riemann_Lab_Test` en retard (~1 mois). À synchroniser avant le prochain run T=100 000.

---
*Handoff.md — Riemann_Lab — hprzeta — MAJ 9 juin 2026 (arb_wrapper ×27 + doc session)*
