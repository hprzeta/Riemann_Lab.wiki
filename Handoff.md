# Handoff — État courant Riemann_Lab
> ⭐ **Fichier à lire en PREMIER à chaque reprise de session.**
> Ne contient **que l'état courant**. L'historique daté est dans `JOURNAL.md`.
> Mis à jour : **6 juin 2026** — logo PNG + vérifications rendu GitHub

---

## ⭐ REPRENDRE ICI

**Branche active :** `Riemann_Lab_IA` (docs/animations) · `Riemann_Lab_C` (calculs)

**État :** Journée complète sur deux fronts.
- *Calculs* : Phase C Option B validée T=10 000 (18.65 z/s, Turing COMPLET). Prochain run : T=100 000 (~5 h, run de nuit).
- *Docs/animations* : 6 animations HTML + index.html 12 corrections, validées Playwright. Mergées dans `main` (`deee522`).
- *Wiki* : `session_20260606.md` créé, `Formules_zeta.md` §22 (Vérif B), `Bibliotheques.md` §15 (chrono_phases) ajoutés. Commit `fb36c42` master.
- *Documentation* : README complet restauré depuis backup mai 2026 (19 432 octets, SHA `9e5bf81`) + section "État actuel — juin 2026" ajoutée (10 142 zéros, v4.1). Fix lien wiki `docs/index.html` ligne 573. 4 branches synchronisées.
- *Logo PNG* : `docs/images/logo_riemann_lab.png` généré via cairosvg (500×235 px, 11 Ko). README (`196af4e` IA → `f178b03` main), wiki `Home.md` (`f49fb74`), 4 branches sync (`71357e0` C · `8090d5e` Test). Rendus vérifiés : HTTP 200 ✅ · README GitHub ✅ · wiki Home ✅ · STACK.md ✅ · `Formules_zeta.md` 22 sections intact ✅. Sidebar "Uh oh!" = artefact JS WebFetch, inoffensif en navigateur.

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
| `d26ed12` | chrono_phases.py + compute_zeros_v4_1.py instrumenté |
| `80da50a` | feat(skill) : phase-c-illinois SKILL.md v0.3.0 |

### Fichiers produits (non commités — dossiers de calculs)

```
src/calculs/optimisation/calculs/v4_1_T1000_20260603_225629/   ← 649 zéros
src/calculs/optimisation/calculs/v4_1_T10000_20260603_225948/  ← 10 141 zéros ⭐
```

---

## Goulots résiduels identifiés

### 1. Goulot O(√t) — illinois_C à grand t

| Plage t | ms/appel illinois_C |
|---|---|
| [300, 500] | ~58.9 ms |
| [7 500, 10 000] | ~159 ms |
| [~20 000] | ~255 ms (extrapolé) |

Extrapolation T=100 000 : ~540 ms/appel → **~5 h** avec 4 workers (~138 067 zéros).
Inexorable sans changer de bibliothèque. Analyse complète : §20 de `Formules_zeta.md`.

### 2. Déséquilibre workers (marginal à T=10 000)

- Worker 0 `[14, 2502]` : concentre les 138 zéros t<300 (mpmath_petit_t)
- Worker 3 `[7503, 10000]` : N_RS maximal → détermine la durée totale
- Impact : marginal (1.4 % fallback à T=10 000). Pertinent pour T=100 000.

---

## Prochaines actions (par priorité)

### 1. ▶️ Run T=100 000 (run de nuit)

```bash
# Estimation : ~5 h (4 workers, goulot O(√t))
cd ~/projet_zeta/src/calculs/optimisation
python compute_zeros_v4_1.py --T_max 100000
```

**Avant de lancer :** échantillon de profil sur t ∈ [20 000, 21 000] pour
vérifier la montée O(√t) (~255 ms/appel attendu).

### 2. Envisager Arb pour T > 100 000

Levier documenté : `acb_dirichlet_hardy_z` (Arb/FLINT) — ×10–20 vs mpmath.
Benchmarker `affinage_arb.py` sur [300, 700] avant toute réécriture.
Voir §12 de `Bibliotheques.md`.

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

| Fichier | Contenu pédagogique | Commits |
|---|---|---|
| `animation_theta.html` | def. Γ, Stirling, eq. fonctionnelle, Backlund, table 10 zéros | `411111d` IA |
| `animation_series_dirichlet.html` | Σ1/nˢ, 3 régimes σ, frontière σ=1, série η | `7363241` IA |
| `animation_produit_eulerien.html` | Π(1−p⁻ˢ)⁻¹, preuve ∞ premiers, Hadamard | `7363241` IA |
| `animation_plan_complexe.html` | Heatmap \|ζ(σ+it)\| (80×110), pôle, zéros LMFDB | `7363241` IA |
| `animation_gamma.html` | Γ(x) Lanczos, pôles, réflexion, lien ξ(s) | `7363241` IA |
| `animation_distribution_zeros.html` | N(T) von Mangoldt, GUE (Wigner-Dyson) | `7363241` IA |

**index.html** (`11cfad0` IA) : 6 pavés animations + 5 cartes cours + référencement croisé (×2).
Playwright (6 animations + index) : 0 erreur JS, 0 erreur KaTeX, sliders réactifs ✅

---

## Documentation enrichie (sessions 3–6 juin 2026)

| Fichier | Sections ajoutées | Commit |
|---|---|---|
| `Formules_zeta.md` | §19 illinois_refine, §20 goulot O(√t), §21 déséquilibre workers | `11cc5b2` wiki |
| `Formules_zeta.md` | **§22 Vérif B — synthèse** : formule \|γ_C − γ_réf\|, ~1e-3/~1e-2, <1e-10 avec polish | `fb36c42` wiki |
| `Bibliotheques.md` | §13 workprec vs fp, §14 ctypes post-fork | `11cc5b2` wiki |
| `Bibliotheques.md` | **§15 chrono_phases.py** — profileur 3+1 phases, résultats T=1000 et T=10 000 | `fb36c42` wiki |
| `session_20260606.md` | Journal complet 6 juin (créé) | `fb36c42` wiki |
| `docs/index.html` | Section performances v2→v4.1 (tableau ×138, 3 leviers) | `71a13fc` main |

---

## Rappels techniques (ne pas reproduire les bugs connus)

| Règle | Source |
|---|---|
| Post-fork obligatoire pour `illinois_mpfr.so` | §14 Bibliotheques.md |
| `fa/fb` depuis Python, pas recalculés en C | §19 Formules_zeta.md |
| `T_SEUIL_ILLINOIS_C = 300.0` — dessous : mpmath_petit_t | CLAUDE.md racine |
| `tol = 1e-12` à 35 dps — jamais `1e-20` | §6.2 Formules_zeta.md |
| `plt.savefig()` + `plt.close()` — jamais `plt.show()` | CLAUDE.md global |
| Valider tout changement de dps sur t ≈ 9900, pas T=1000 | §6.5.3 Formules_zeta.md |
| Illinois_C pur : erreur position ~1e-4 à 1e-2 (pas LMFDB) | §22 Formules_zeta.md |

---

## État des branches (6 juin 2026 — 23h00)

| Branche | Dernier commit | Note |
|---|---|---|
| `main` | `f178b03` | merge IA→main — logo PNG statique ✅ |
| `Riemann_Lab_IA` | `196af4e` | fix(readme): logo PNG statique ✅ |
| `Riemann_Lab_C` | `71357e0` | merge main→C — logo PNG statique ✅ |
| `Riemann_Lab_Test` | `8090d5e` | merge main→Test — logo PNG statique ✅ |
| wiki `master` | `fa77842` | Home.md — logo PNG via URL absolue ✅ |

> Les 4 branches sont synchronisées sur le logo PNG (`docs/images/logo_riemann_lab.png`, 500×235 px, 11 Ko).

---
*Handoff.md — Riemann_Lab — hprzeta — MAJ 6 juin 2026 (logo PNG)*
