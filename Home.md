# 🔬 Riemann_Lab — Wiki

> **Exploration de l'Hypothèse de Riemann et de la fonction ζ(s)**
> Calcul numérique · Visualisation · Intelligence Artificielle · Preuves formelles
> — *hprzeta, 2025–2026*

---

## 📚 Navigation principale

| Page | Statut | Description |
|------|--------|-------------|
| [🗺️ Parcours complet — cours niveaux 0→5](🗺️-parcours-complet) | ✅ | Tableau récapitulatif des 6 sessions, formules clés, scripts |
| [🧮 Documentation générale du projet ζ(s)](🧮-WIKI‐-Projet-Zêta) | ✅ | Vue d'ensemble du projet, état d'avancement |
| [🧭 Guide Git & GitHub](🧭-Guide-Git-GitHub) | ✅ | Workflow complet, branches, commits, wiki |
| [🖥️ Guide Vscode WorkSpaces](🖥%EF%B8%8F-Guide-VSCode-Bonnes-Pratiques) | ✅ | Techniques complet  |
| [📐 Symboles mathématiques](📐-Tableau-Symboles-Mathématiques) | ✅ | Référence rapide — notations d'analyse complexe |
| [🔬 Interprétation des premiers tests T40](🔬-Interprétation-des-résultats-de-tests) | ✅ | Résultats T40 — 6 zéros validés vs LMFDB |
| [Étape 1 — Calcul des zéros](Étape-1-–-Calcul-des-zéros-non-triviaux) | 🟡 | 206 zéros calculés (V1)— crash t≈432, 10142 zéros validés (V2), optimisation en cours (V3) |
| [📚 Partie 1 — La Théorie de l'Étape 1](📚-Partie-1-_-La-Théorie-Étape-1) | ✅ | ζ(s), Z(t), θ(t), équation fonctionnelle, fonction Γ |
| [Étape 2 — Visualisations avancées](Étape-2-–-Visualisations-avancées) | ⚪ | Graphiques 2D/3D *(à venir)* |
| [Étape 3 — Intelligence artificielle](Étape-3-–-Intelligence-artificielle) | ⚪ | Réseaux de neurones, FrobeniusLearner *(à venir)* |
| [Étape 4 — Preuves formelles Lean](Étape-4-–-Preuves-formelles-Lean) | ⚪ | Formalisation Lean 4 *(à venir)* |

---

## 🎯 État d'avancement

```
✅ Infrastructure   Ubuntu TLS · Python 3.12 · mpmath · zeta_env · Codespaces
✅ Théorie          ζ(s), Z(t), θ(t), Γ, équation fonctionnelle documentées
✅ Tests T40        6 zéros — précision ~10⁻¹⁵ — validés vs LMFDB
🟡 Étape 1          206 zéros calculés en v1 — overflow à t≈432  
                    Correction et 10142 zéros validés en v2
                    Phase d'optimisation time en cours en v3
⚪ Étape 2          Visualisations avancées
⚪ Étape 3          IA — ZetaCoeffNet, FrobeniusLearner
⚪ Étape 4          Preuves formelles Lean 4
```

---

## 📐 Rappel des formules clés

### Fonction zêta de Riemann
$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p\ \text{premier}} \frac{1}{1-p^{-s}}, \quad \text{Re}(s) > 1$$

### Hypothèse de Riemann
> Tous les zéros **non triviaux** de ζ(s) vérifient $\text{Re}(s) = \dfrac{1}{2}$

### Fonction Z de Hardy (détection des zéros)
$$Z(t) = e^{i\theta(t)} \cdot \zeta\!\left(\tfrac{1}{2}+it\right) \in \mathbb{R}$$

Un changement de signe de $Z(t)$ ↔ un zéro de $\zeta$ sur la droite critique.

### Fonction θ(t) de Riemann-Siegel
$$\theta(t) = \text{Im}\!\left[\ln\Gamma\!\left(\tfrac{1}{4}+\tfrac{it}{2}\right)\right] - \frac{t}{2}\ln\pi$$

**▶ Visualisation interactive :** [animation_theta.html](https://hprzeta.github.io/Riemann_Lab/animation_theta.html)

### Formule de Riemann–von Mangoldt
$$N(T) \approx \frac{T}{2\pi}\ln\!\left(\frac{T}{2\pi e}\right)$$
*Estimation du nombre de zéros jusqu'à la hauteur T.*

---

## 🔬 Derniers résultats — Étape 1

| # | Partie imaginaire $t$ | Écart vs LMFDB |
|---|----------------------|----------------|
| 1 | 14.134725141734693 | 0.00e+00 ✅ |
| 2 | 21.022039638771556 | 0.00e+00 ✅ |
| 3 | 25.010857580145689 | 0.00e+00 ✅ |
| 4 | 30.424876125859512 | 0.00e+00 ✅ |
| 5 | 32.935061587739185 | 0.00e+00 ✅ |
| 6 | 37.586178158825675 | 7.11e-15 ✅ |
| … | V1 jusqu'à t≈432 | 206 zéros calculés. Arrêt crash overflow ❌ |
| … | V2 totalité t=9998 | 10 142 zéros validés en 21h  ✅ |
| … | V3 totalité t=9998 | Optimisation V2 en cours, Objectif ≈ 45 mn 🟡 |

> Méthode1 (V1 -> V2): Fonction Z de Hardy + affinage Illinois · `mpmath` 50 décimales. 

> Méthode2 (V2 -> V3): Formule Riemann-Siegel .Parallelisation calculs .Vectorisation numpy batch · Benchmarks GPU Nvida.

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
*Dernière mise à jour : 22 mai 2026 — 107 lignes*
