<p align="center"><img src="https://raw.githubusercontent.com/hprzeta/Riemann_Lab/main/docs/images/header_riemann_lab.svg" width="600"/></p>

# 🔬 Riemann_Lab — Wiki

> **Exploration de l'Hypothèse de Riemann et de la fonction ζ(s)**
> Calcul numérique · Visualisation · Intelligence Artificielle · Preuves formelles
> — *hprzeta, 2025–2026*

> 📍 **État au 11/11/2026** — pipeline **V17** en production (depuis le 03/11/2026) · T=100 000 : **138 069 zéros** (distribué PC1+PC2 : 1,84 min ; PC1 seul : 2 min 40 s) · T=5·10⁶ complété : **10 016 474 zéros** (référence interne, publication non décidée).

---

## 📚 Navigation principale

| Page | Statut | Description |
|------|--------|-------------|
| [🗺️ Parcours complet — cours niveaux 0→5](Parcours-complet) | ✅ | Tableau récapitulatif des 6 sessions, formules clés, scripts |
| [🧮 Documentation générale du projet ζ(s)](Projet-Zeta) | ✅ | Vue d'ensemble du projet, état d'avancement |
| [🧭 Guide Git & GitHub](Guide-Git-GitHub) | ✅ | Workflow complet, branches, commits, wiki |
| [🖥️ Guide Vscode WorkSpaces](Guide-VSCode-Bonnes-Pratiques) | ✅ | Techniques complet  |
| [🔑 Guide API Console Anthropic](Guide-API-Console-Anthropic) | ✅ | Créer et protéger une clé API, usage et facturation |
| [📐 Symboles mathématiques](Tableau-Symboles-Mathematiques) | ✅ | Référence rapide — notations d'analyse complexe |
| [🔬 Interprétation des premiers tests T40](Interpretation-des-resultats-de-tests) | ✅ | Résultats T40 — 6 zéros validés vs LMFDB |
| [Étape 1 — Calcul des zéros](Etape-1-Calcul-des-zeros-non-triviaux) | ✅ | v1 → V17 — 138 069 zéros à T=100 000 ; 10 016 474 zéros à T=5·10⁶ ; V17 en production |
| [Partie 1 — La Théorie de l'Étape 1](Partie-1-La-Theorie-Etape_1) | ✅ | ζ(s), Z(t), θ(t), équation fonctionnelle, fonction Γ |
| [Étape 2 — Visualisations avancées](Animations) | 🔄 | 12 animations en ligne (GitHub Pages) ; graphiques 2D/3D *(en cours)* |
| [Étape 3 — Intelligence artificielle](Guide-Ollama-Pratique) | 🔄 | RAG BrainVault (1258 passages, `rag_query.py`) ; réseaux de neurones, FrobeniusLearner *(en cours / à venir)* |
| Étape 4 — Preuves formelles Lean | ⚪ | Formalisation Lean 4 *(à venir)* |
| [🏗️ Architecture hardware & mur de latence](Plancher-Hardware-Architecture) | ✅ | i7 schéma ASCII · mur de latence · tableau v1→v12 · planchers absolus |
| [🗂️ Structure projet complète](Structure-Projet-Complet) | ✅ | Arbre des dossiers · rôles fichiers clés · liens wiki · branches |

---

## 📖 Cours — Parcours structuré (niveaux 0 → 5)

| Niveau | Page | Thèmes |
|--------|------|--------|
| 📋 | [Méthode d'apprentissage](Methode) | Hiérarchie des prérequis · approche théorie → animation → code |
| 🔢 0 | [Prérequis — Nombres complexes](niveau-0-prerequis) | $z = a+ib$ · $e^{i\theta}$ · cercle unité · module · argument |
| 📈 1 | [Suites, séries et exponentielle complexe](niveau-1-series) | Convergence · Taylor · $\zeta(s) = \sum 1/n^s$ · série harmonique |
| 🌀 2 | [Analyse complexe](niveau-2-analyse-complexe) | Holomorphie · Cauchy · prolongement analytique de $\zeta$ |
| 🎯 3 | [Fonction Γ, Dirichlet et équation fonctionnelle](niveau-3-gamma-dirichlet) | $\Gamma(s)$ · Mellin · produit eulérien · équation fonctionnelle |
| ζ 4 | [Zéros, Hardy et Riemann-Siegel](niveau-4-zeta) | HR · $Z(t)$ · $\theta(t)$ · formule de Riemann-Siegel · détection numérique |
| 🏆 5 | [Expert — TNP, GUE, fonctions L](niveau-5-expert) | TNP · formule explicite · matrices aléatoires · fonctions $L$ · cryptographie |

---

## 🎬 Animations interactives

Douze animations pédagogiques disponibles sur [GitHub Pages](https://hprzeta.github.io/Riemann_Lab/) :

| Animation | Description | Niveau |
|-----------|-------------|--------|
| [θ(t) de Riemann-Siegel](https://hprzeta.github.io/Riemann_Lab/animation_theta.html) | θ(t), Z(t), Backlund — 3 vues simultanées | 4 |
| [Séries de Dirichlet](https://hprzeta.github.io/Riemann_Lab/animation_series_dirichlet.html) | Convergence $\sum 1/n^s$, frontière $\sigma=1$ | 1 |
| [Produit eulérien](https://hprzeta.github.io/Riemann_Lab/animation_produit_eulerien.html) | $\prod(1-p^{-s})^{-1}$, premiers infinis | 1-3 |
| [Plan complexe](https://hprzeta.github.io/Riemann_Lab/animation_plan_complexe.html) | Heatmap $\lvert\zeta\rvert$, bande critique, zéros | 2 |
| [Fonction Γ](https://hprzeta.github.io/Riemann_Lab/animation_gamma.html) | Pôles, réflexion Euler, lien $\xi$ | 3 |
| [Distribution des zéros](https://hprzeta.github.io/Riemann_Lab/animation_distribution_zeros.html) | $N(T)$, GUE vs Poisson | 4-5 |
| [Zéros non triviaux](https://hprzeta.github.io/Riemann_Lab/animation_zeros_non_triviaux.html) | Plan ℂ + $Z(t)$ + HR | 4 |
| [Mur de latence](https://hprzeta.github.io/Riemann_Lab/animation_mur_latence.html) | Goulot $O(\sqrt{t})$, performance v4.1 | 5 |
| [Distribution des gaps — GUE vs STEP](https://hprzeta.github.io/Riemann_Lab/animation_gaps_gue.html) | Écarts entre zéros, GUE, pas de scan | 5 |
| [Illinois adaptatif — v7 : 2 phases de calcul](https://hprzeta.github.io/Riemann_Lab/animation_illinois_adaptatif.html) | Affinage Illinois en deux phases | 5 |
| [Coût RS — N_termes et bottleneck illinois_C](https://hprzeta.github.io/Riemann_Lab/animation_ntermes_rs.html) | Nombre de termes Riemann-Siegel, goulot de l'affinage | 5 |
| [Précision mpfr & limbs — le vrai levier v7](https://hprzeta.github.io/Riemann_Lab/animation_prec_mpfr.html) | Précision mpfr, limbs, effet sur la vitesse | 5 |

→ Voir [[Animations]] pour la description complète de chaque animation.

---

## 🎯 État d'avancement

```
✅ Infrastructure   Ubuntu · Python 3.12 · mpmath · zeta_env · Phase C (libmpfr)
✅ Théorie          ζ(s), Z(t), θ(t), Γ, équation fonctionnelle documentées
✅ Tests T40        6 zéros — précision ~10⁻¹⁵ — validés vs LMFDB
✅ Étape 1          V17 en production (03/11/2026) — 138 069 zéros à T=100 000 · Turing COMPLET ✅
                    T=400 000 : 640 526 zéros · T=5·10⁶ : 10 016 474 zéros (97 retrouvés le 05/11)
                    Historique : v12 9.2 min · v15 4.4 min · v16 1.6 min (voir Étape 1)
✅ Animations       12 animations pédagogiques GitHub Pages (8 en juin 2026 + 4 ajoutées depuis)
✅ Logo SVG         Logo animé (ζ doré, ligne critique Re(s)=½, 6 zéros pulsants) — juin 2026
🔄 Étape 2          Visualisations avancées — 12 animations en ligne, graphiques 2D/3D à poursuivre
🔄 Étape 3          IA — RAG BrainVault réingéré (1258 passages, 04/10/2026) ; ZetaCoeffNet, FrobeniusLearner à venir
⚪ Étape 4          Preuves formelles Lean 4
```

### 📄 Pages de référence

| Page | Lien wiki |
|------|-----------|
| 🏗️ Architecture hardware & mur de latence | [[Plancher-Hardware-Architecture]] |
| 🗂️ Structure projet complète | [[Structure-Projet-Complet]] |

---

## 📐 Rappel des formules clés

### Fonction zêta de Riemann
$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p\ \text{premier}} \frac{1}{1-p^{-s}}, \quad \text{Re}(s) > 1$$

### Hypothèse de Riemann
> Tous les zéros **non triviaux** de ζ(s) vérifient $\text{Re}(s) = \dfrac{1}{2}$

### Fonction Z de Hardy (détection des zéros)
$$Z(t) = e^{i\theta(t)} \cdot \zeta\left(\tfrac{1}{2}+it\right) \in \mathbb{R}$$

Un changement de signe de $Z(t)$ ↔ un zéro de $\zeta$ sur la droite critique.

### Fonction θ(t) de Riemann-Siegel
$$\theta(t) = \text{Im}\left[\ln\Gamma\left(\tfrac{1}{4}+\tfrac{it}{2}\right)\right] - \frac{t}{2}\ln\pi$$

**▶ Visualisation interactive :** [animation_theta.html](https://hprzeta.github.io/Riemann_Lab/animation_theta.html)

### Formule de Riemann–von Mangoldt
$$N(T) \approx \frac{T}{2\pi}\ln\left(\frac{T}{2\pi e}\right)$$
*Estimation du nombre de zéros jusqu'à la hauteur T.*

---

## 🔬 Derniers résultats — V17 (mesures du 03 au 05/11/2026) ; historique v2 / v12

| # | Partie imaginaire $t$ | Écart vs LMFDB |
|---|----------------------|----------------|
| 1 | 14.134725141735 | 7.46e-14 ✅ |
| 2 | 21.022039638772 | 0.00e+00 ✅ |
| 3 | 25.010857580145 | 2.13e-13 ✅ |
| 4 | 30.424876125860 | 0.00e+00 ✅ |
| 5 | 32.935061587739 | 0.00e+00 ✅ |
| 6 | 37.586178158826 | 2.13e-14 ✅ |
| 7 | 40.918719012148 | 8.53e-14 ✅ |
| 8 | 43.327073280915 | 7.11e-15 ✅ |
| 9 | 48.005150881167 | 0.00e+00 ✅ |
| 10 | 49.773832477672 | 7.11e-15 ✅ |
| … | T=10 000 | **10 142 zéros** — 2.3 min — Turing COMPLET ✅ |
| … | T=100 000 v2 | **138 039 zéros** — 105.1 min — 30 manquants ❌ |
| … | T=100 000 **v12** (13 juin 2026) | **138 069 zéros** — **9.2 min** — **0 manquant ✅** · ×16.9 vs v10 · Turing COMPLET ✅ |
| … | T=100 000 **V17 distribué PC1+PC2** (05/11/2026) | **138 069 zéros** — **1,84 min** — Turing COMPLET ✅ |
| … | T=100 000 **V17 PC1 seul** (05/11/2026) | **138 069 zéros** — **2 min 40 s** |
| … | T=20 000 **V17 distribué** (05/11/2026) | **22 491 zéros** — 0,53 min — Turing COMPLET ✅ |
| … | T=400 000 **V17** (03/11/2026) | **640 526 zéros** — 10 h 24 — Turing COMPLET ✅ (3 zéros hors bracket corrigés) |
| … | T=5·10⁶ jeu V13 + 97 (05/11/2026) | **10 016 474 zéros** — Turing COMPLET ✅ — référence interne, publication non décidée |

> **v4.1** : Z(t) vectorisé numpy + Illinois C/libmpfr (PREC=170) + Arb/FLINT ×27 · 4 workers · STEP adaptatif.
> LMFDB : 19/20 à ≤ 10⁻¹⁰ · score standard Turing-Backlund.
>
> **V17** : `consolider()` à la place de la déduplication à 0,01, journal JSONL des échecs, checkpoints atomiques, `_elargir_bracket`, rescan décalé. Les temps « distribué » utilisent PC1+PC2 ; « PC1 seul » utilise PC1 uniquement. Détail : [[Etape-1-Calcul-des-zeros-non-triviaux]] et [[analyse_problemes_v16_v17]].

---

## 🌿 Branches du dépôt

| Branche | Rôle |
|---------|------|
| `Riemann_Lab_IA` ⭐ | Développement principal — Local Python 3.12, Zeta_env |
| `Riemann_Lab_C` | Développement C -Optimisation (Phase C — Illinois en C/libmpfr)  |
| `Riemann_Lab_Test` | Expérimentations occasionnelles, Inline Tests, CodeSpaces |
| `main` | Branche stable de référence |

---

## 🔗 Liens utiles

- [📦 Code source](https://github.com/hprzeta/Riemann_Lab/tree/Riemann_Lab_IA/src)
- [🐛 Issues](https://github.com/hprzeta/Riemann_Lab/issues)
- [🚀 GitHub Pages](https://hprzeta.github.io/Riemann_Lab/)
- [🗄️ LMFDB — Base de données L-fonctions](https://www.lmfdb.org/zeros/zeta/)
- [📖 Formule de Riemann–von Mangoldt](https://fr.wikipedia.org/wiki/Formule_de_Riemann-von_Mangoldt)

---
*Dernière mise à jour : 12 novembre 2026 (liens des Étapes 2 à 4 corrigés) · 11 novembre 2026 — V17 en production · T=100k : 138 069 zéros · T=5·10⁶ : 10 016 474 zéros · 12 animations · 12 novembre 2026 (pages renommées sans accents : liens mis à jour, D26) — 170 lignes · 8 décembre 2026 (nombres de zéros recalés sur les journaux) · 8 décembre 2026 (durée v12 à T=100 000 recalée sur le journal)*
