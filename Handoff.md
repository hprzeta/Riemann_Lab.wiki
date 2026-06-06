# Handoff — État courant Riemann_Lab
> ⭐ **Fichier à lire en PREMIER à chaque reprise de session.**
> Ne contient **que l'état courant**. L'historique daté est dans `JOURNAL.md`.
> Mis à jour : **6 juin 2026 — 18h50** — session maintenance + pdf_to_md (Riemann_Lab_IA)

---

## ⭐ REPRENDRE ICI

**Branche active :** `Riemann_Lab_IA` (docs/animations) · `Riemann_Lab_C` (calculs)

**État :** Session maintenance — instrumentation v4.1 confirmée sur `Riemann_Lab_C`
(`d26ed12` ancêtre de `191d60a`). Nettoyage `.gitignore` (calculs/, test-results/).
8 PDFs de cours + `pdf_to_md_voie_b5.sh` ajoutés. 13 MD Voie_b_5 regénérés (28 fichiers).
Calculs : Phase C Option B validée T=10 000, run T=100 000 à lancer (run de nuit, ~5 h).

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

## Situation actuelle — Phase C Option B

### Derniers résultats validés (3 juin 2026)

| Run | Zéros | Vitesse | Turing | LMFDB | illinois_C |
|---|---|---|---|---|---|
| T=300 | 138/138 | ~1.9 z/s | COMPLET | 19/20 | 0 % (normal, t<300) |
| T=1000 | 649/649 | **16.15 z/s** | COMPLET | 19/20 | 78.7 % |
| T=10 000 | 10 141 | **18.65 z/s** | COMPLET | 19/20 | **98.6 %** |

> **Zéro #20 stable :** γ₂₀ donne un écart de 8.06×10⁻¹⁰ dans tous les runs — cas limite
> reproductible, non un bug (croisement plat, §5.6 de Formules_zeta.md).

### Commits clés (Riemann_Lab_C)

| Commit | Description |
|---|---|
| `581e34d` | feat(phase-C) : Option B — illinois_refine (fa/fb depuis Python) |
| `80da50a` | feat(skill) : phase-c-illinois SKILL.md v0.3.0 |
| `2ef3cf2` | feat(skills) : riemann-code-review/lab/security-review versionnés |

### Fichiers produits (non commités — dossiers de calculs)

```
calculs/v4_1_T300_20260602_162919/      ← 138 zéros
calculs/v4_1_T1000_20260602_163940/     ← 649 zéros
src/calculs/optimisation/calculs/v4_1_T1000_20260603_225629/
src/calculs/optimisation/calculs/v4_1_T10000_20260603_225948/  ← 10 141 zéros ⭐
```

---

## Goulots résiduels identifiés

### 1. Goulot O(√t) — illinois_C à grand t

À mesure que t croît, `N_RS = ⌊√(t/2π)⌋` augmente → chaque appel illinois_C coûte plus cher :

| Plage t | ms/appel illinois_C |
|---|---|
| [300, 500] | ~58.9 ms |
| [7 500, 10 000] | ~159 ms |

Extrapolation T=100 000 : ~540 ms/appel → **~5 h** avec 4 workers (~138 067 zéros).
Inexorable sans changer de bibliothèque (→ Arb, voir plus bas).

### 2. Déséquilibre workers (marginal à T=10 000)

- Worker 0 `[14, 2502]` : concentre les 138 zéros t<300 (mpmath_petit_t)
- Worker 3 `[7503, 10000]` : N_RS maximal, plus lent → détermine la durée totale
- À T=10 000 : impact marginal (1.4 % fallback). Pertinent pour T=100 000.

---

## Prochaines actions (par priorité)

### 1. ▶️ Run T=100 000 (run de nuit)

```bash
# Estimation : ~5 h (4 workers, goulot O(√t))
# Lancer en fin de journée
cd ~/projet_zeta/src/calculs/optimisation
python compute_zeros_v4_1.py --T_max 100000
```

**Avant de lancer :** faire un échantillon de profil sur t ∈ [20 000, 21 000] pour
vérifier la montée en coût O(√t) (~255 ms/appel attendu à t~20 000).

### 2. Rapport v5 → v4.1

Structure identique à `analyse_problemes_v5_v4_1_20260602.md` (déjà dans le wiki).
Sections : contexte → biais ~0.3 → Option B → résultats → goulot O(√t).
Destination : `pdf/optimisation/` + wiki.

### 3. Envisager Arb pour T > 100 000

Le levier documenté est `acb_dirichlet_hardy_z` (Arb/FLINT) — ×10–20 vs mpmath.
Décision : benchmarker `affinage_arb.py` sur [300, 700] avant toute réécriture.
Voir §12 de `Bibliotheques.md` pour l'API.

---

## Skills versionnés (4 branches synchronisées — 4 juin 2026)

| Skill | Version | Branches |
|---|---|---|
| `phase-c-illinois` | v0.3.0 | C ✅ IA ✅ Test ✅ main ✅ |
| `riemann-code-review` | — | C ✅ IA ✅ Test ✅ main ✅ |
| `riemann-lab` | — | C ✅ IA ✅ Test ✅ main ✅ |
| `riemann-security-review` | — | C ✅ IA ✅ Test ✅ main ✅ |

---

## Animations interactives — session 6 juin 2026

Six fichiers HTML dans `docs/`, dark theme KaTeX + canvas + sliders, vérifiés Playwright.

| Fichier | Contenu pédagogique | Interactivité | Commits |
|---|---|---|---|
| `animation_theta.html` | Réécriture complète : def. exacte Γ, Stirling, eq. fonctionnelle, Backlund, table 10 zéros | Slider t → 3 vues simultanées (θ(t), Z(t), plan ℂ) | `411111d` IA |
| `animation_series_dirichlet.html` | Convergence Σ1/nˢ, 3 régimes σ, frontière σ=1, série η alternée | Sliders σ + N termes | `7363241` IA |
| `animation_produit_eulerien.html` | Π(1−p⁻ˢ)⁻¹, preuve ∞ premiers, Hadamard | Sliders σ + nb premiers (jusqu'à p=97) | `7363241` IA |
| `animation_plan_complexe.html` | Heatmap \|ζ(σ+it)\| (grille 80×110), pôle s=1, bande critique, zéros | Sliders σ + t + coupes | `7363241` IA |
| `animation_gamma.html` | Γ(x) réel (Lanczos), pôles, réflexion Euler, \|Γ(½+it)\|=√(π/cosh(πt)), lien ξ | Sliders x + t | `7363241` IA |
| `animation_distribution_zeros.html` | N(T) von Mangoldt, espacements normalisés, GUE vs Poisson, table 20 spacings | Slider T | `7363241` IA |

**Index mis à jour** (`11cfad0` IA → `6bc2fb2` main) :
- Grille animations : 6 pavés `links-grid` (∑ ∏ ℂ Γ ⊞ θ)
- Grille cours : 5 nouvelles cartes ANIMATION + theta enrichi
- Chaque animation référencée 2 fois (pavé haut + carte cours bas)

**Vérification Playwright** (6 juin 2026, headless Chromium) :
- 6 animations sur 6 : 0 erreur JS, 0 erreur KaTeX, canvas non-vides, sliders réactifs
- index.html : 48 KaTeX, 9 pavés animations, 15 cartes cours, 5 liens nouveaux ✅

---

## Documentation enrichie (sessions 3–4 juin)

| Fichier | Sections ajoutées | Commit |
|---|---|---|
| `Formules_zeta.md` | §19 illinois_refine, §20 goulot O(√t), §21 déséquilibre workers | `11cc5b2` wiki |
| `Bibliotheques.md` | §14 ctypes post-fork, comparatif ms/appel | `11cc5b2` wiki |
| `SKILL.md phase-c-illinois` | v0.3.0 — Option B, gains mesurés, étapes restantes | `2ef3cf2` C |
| `docs/index.html` | Section performances v2→v4.1 (tableau ×138, 3 leviers, métriques) | `71a13fc` main |

`docs/index.html` synchronisé sur les 4 branches (C `6dfb282`, IA `5720afb`, Test `a3b3edb`, main `71a13fc`).
| `JOURNAL.md` | Session 4 juin ajoutée en tête (doc wiki + site + skills) | `7ee88a4` wiki |
| `JOURNAL.md` | Sync final 4 branches ajouté en tête | `c783ef7` wiki |

---

## Rappels techniques (ne pas reproduire les bugs connus)

| Règle | Source |
|---|---|
| Post-fork obligatoire pour `illinois_mpfr.so` | §2 SKILL phase-c-illinois |
| `fa/fb` depuis Python, pas recalculés en C | §19 Formules_zeta.md |
| `T_SEUIL_ILLINOIS_C = 300.0` — dessous : mpmath_petit_t | CLAUDE.md racine |
| `tol = 1e-12` à 35 dps — jamais `1e-20` | §6.2 Formules_zeta.md |
| `plt.savefig()` + `plt.close()` — jamais `plt.show()` | CLAUDE.md global |
| Valider tout changement de dps sur t ≈ 9900, pas T=1000 | §6.5.3 Formules_zeta.md |

---

## État des branches (6 juin 2026 — fin de session animations)

| Branche | Dernier commit | Note |
|---|---|---|
| `main` | `6bc2fb2` | merge IA → main (6 animations + index) ✅ |
| `Riemann_Lab_IA` | `b41b448` | chore(docs): regénérer 13 MD Voie_b_5 + supprimer doublon ✅ |
| `Riemann_Lab_Test` | `244875a` | merge main → Test (6 juin 2026) ✅ |
| `Riemann_Lab_C` | `191d60a` | calculs — Phase C Option B |

> `Riemann_Lab_IA` est en avance sur `main` (commits de maintenance non encore mergés).

---
---

## Session 6 juin 2026 — 18h45 — maintenance + pdf_to_md

| Action | Commit / Résultat |
|---|---|
| Vérification `chrono_phases.py` + `compute_zeros_v4_1.py` sur `Riemann_Lab_C` | `d26ed12` déjà présent (ancêtre `191d60a`) ✅ |
| `.gitignore` : ajout `calculs/` + `test-results/` | `d6541e5` IA |
| Ajout 8 PDFs cours (`pdf/cours/`) + `pdf_to_md_voie_b5.sh` | `0deda6c` IA |
| `bash pdf_to_md_voie_b5.sh` — regénération MD Voie_b_5 | 13 OK · 1 introuvable (déjà présent) |
| Suppression doublon `13_pave2-index_primalite.md` | 28 fichiers MD restants |
| Commit MD regénérés | `b41b448` IA |

---
*Handoff.md — Riemann_Lab — hprzeta — Créé le 4 juin 2026 — MAJ 6 juin 2026 18h50*
