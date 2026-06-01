# 📋 Méthode d'apprentissage — Riemann Lab
> Auteur : hprzeta · Mise à jour : 1ᵉʳ juin 2026

## 1. Hiérarchie des prérequis — du sol au sommet

```
NIVEAU 0 — Le sol (lycée/début fac)
├── Suites et limites
├── Dérivées et intégrales (réelles)
├── Nombres complexes (forme algébrique, trigonométrique)
└── Trigonométrie (sin, cos, exp(iθ), cercle unité)

NIVEAU 1 — Les fondations
├── Séries numériques (convergence, critères)
├── Développements limités
├── Fonctions de variable complexe (bases)
└── Exponentielle complexe e^(iθ) = cos θ + i sin θ

NIVEAU 2 — La structure
├── Analyse complexe (holomorphie, Cauchy)
├── Intégration complexe (théorème des résidus)
├── Prolongement analytique
└── Fonctions méromorphes (pôles, singularités)

NIVEAU 3 — L'outil
├── Fonction Γ (Gamma) et factorielle
├── Séries de Dirichlet
├── Topologie de base (ouvert, compact, connexe)
└── Transformée de Mellin

NIVEAU 4 — La cible : ζ(s)
├── Définition, convergence, pôle en s=1
├── Équation fonctionnelle
├── Fonction Z de Hardy, θ(t)
├── Formule de Riemann-Siegel
└── Hypothèse de Riemann

NIVEAU 5 — Expert
├── Théorème des nombres premiers
├── Formule explicite de Riemann
├── Théorie GUE (matrices aléatoires)
├── Fonctions L généralisées
└── Connexions cryptographiques
```

---

## 2. Méthode d'apprentissage : théorie → formule → animation → code

À chaque session sur un concept :

```
① Rappel théorique (définition, intuition géométrique)
       ↓
② Formule avec chaque symbole expliqué
       ↓
③ Exemple numérique à la main (petit calcul)
       ↓
④ Animation ou visualisation Python
       ↓
⑤ Module Python réutilisable (dans src/)
```

> **Règle permanente :** chaque formule est toujours accompagnée de son rappel théorique.
> Demandez `/zeta-lab` pour activer ce mode explicitement.

---

## 3. Ressources recommandées

| Niveau | Ressource | Format |
|--------|-----------|--------|
| 0-1 | **3Blue1Brown** (Essence of Calculus, Complex numbers) | Vidéo animée |
| 1-2 | **Paul's Online Math Notes** (pauls.lamar.edu) | Texte + exemples |
| 2-3 | **Visual Complex Analysis** — Needham | Livre, très visuel |
| 3-4 | **Riemann's Zeta Function** — Edwards | Livre de référence |
| 4-5 | **arXiv math.NT** | Papers de recherche |

---

## 4. Outils cartes mentales → intégration `.md`

### Markmap ⭐ — recommandation principale
Convertit directement un `.md` en carte mentale interactive.
```bash
pip install markmap-cli
markmap mon_fichier.md   # génère un HTML interactif
```

### Obsidian ⭐⭐ — pour le long terme
Éditeur `.md` avec graph view natif — visualise les connexions entre notes.
Très utilisé par les chercheurs. Gratuit.

### Mermaid — dans vos `.md` directement
Diagrammes as-code, rendu automatiquement par GitHub :
````markdown
```mermaid
graph TD
    A[ζ s ] --> B[Série de Dirichlet]
    A --> C[Produit d Euler]
    B --> D[Convergence Re s > 1]
    C --> E[Nombres premiers]
```
````

### draw.io — pour les schémas complexes
Gratuit, exporte en PNG/SVG pour vos `.md`.

---

## 5. Structure du wiki cours

```
Riemann_Lab.wiki/
├── 📚 cours/
│   ├── 🔢 niveau-0-prerequis.md       ← suites, dérivées, complexes
│   ├── 📈 niveau-1-series.md          ← séries, DL, exp complexe
│   ├── 🌀 niveau-2-analyse-complexe.md
│   ├── 🎯 niveau-3-gamma-dirichlet.md
│   ├── ζ  niveau-4-zeta.md
│   └── 🏆 niveau-5-expert.md
├── 📐 formules/
│   ├── 📋 formulaire-zeta.md
│   └── 🎬 animations.md
└── ✏️ exercices/
    ├── 📝 exo-niveau-0.md
    └── 📝 exo-niveau-1.md
```

---

## 6. Principe des exercices

Toujours liés à $\zeta(s)$. Exemple :
> *"Calculez la somme des 10 premiers termes de ζ(2) à la main, puis vérifiez avec mpmath"*

Chaque exercice produit un module Python réutilisable rangé dans `src/`.

---
*Auteur : hprzeta · Dernière mise à jour : 1ᵉʳ juin 2026 — ~140 lignes*
