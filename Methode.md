# 📋 Méthode d'apprentissage — Riemann Lab

> **Fichier :** Methode.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-06-03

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

> ⚠️ **GitHub Wiki ne sert PAS les pages depuis un sous-dossier.** Toute page doit être
> à la **racine** du dépôt wiki. On utilise donc des **noms de fichiers à plat**, jamais
> une arborescence de dossiers. *(Vérifié en production : une page placée dans `formules/`
> n'était tout simplement pas accessible — d'où le déplacement de `Animations.md` à la racine.)*

Disposition réelle (tout à la racine de `Riemann_Lab.wiki/`) :

```
Riemann_Lab.wiki/
├── niveau-0-prerequis.md        ← suites, dérivées, complexes
├── niveau-1-series.md           ← séries, DL, exp complexe
├── niveau-2-analyse-complexe.md
├── niveau-3-gamma-dirichlet.md
├── niveau-4-zeta.md
├── niveau-5-expert.md
├── Formules_zeta.md             ← formulaire ζ
├── Animations.md                ← animations / visualisations
├── Bibliotheques.md             ← bibliographie / références
└── ... (autres pages, toujours à plat)
```

> 💡 Pour **regrouper visuellement** des pages liées, on **préfixe le nom**
> (ex. `cours-niveau-0-prerequis.md`) plutôt que de créer un dossier `cours/`.
> Liens internes entre pages : `[[Nom de la page]]`.

---

## 6. Principe des exercices

Toujours liés à $\zeta(s)$. Exemple :
> *"Calculez la somme des 10 premiers termes de ζ(2) à la main, puis vérifiez avec mpmath"*

Chaque exercice produit un module Python réutilisable rangé dans `src/`.

---
*Methode.md · wiki racine · branche master · hprzeta · MAJ 2026-06-03 · 14 novembre 2026 (date du pied de page mise à jour) · 150 lignes*
