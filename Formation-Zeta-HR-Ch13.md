[← Chapitre 12](Formation-Zeta-HR-Ch12) · [Sommaire](Formation-Zeta-HR) · [Chapitre 14 →](Formation-Zeta-HR-Ch14)

# Chapitre 13 — Produit d'Euler & nombres premiers

*Sources fusionnées : Perplexity (Partie IX, Écran 4). Fil conducteur : le pont entre ζ et les nombres premiers, exploité au Chapitre 14.*

## Formule clé

$$\zeta(s) = \prod_{p\text{ premier}} \frac{1}{1-p^{-s}} \qquad (\mathrm{Re}(s)>1)$$

**Statut : théorème prouvé** (Euler, 1737, pour $s$ réel ; extension à $s$ complexe immédiate).

---

### 🟢 Niveau Débutant — Lycée

Chaque nombre entier se décompose de façon **unique** en produit de nombres premiers (théorème fondamental de l'arithmétique). Le produit d'Euler traduit exactement ce fait : au lieu de sommer sur tous les entiers, on peut « fabriquer » $\zeta(s)$ à partir des seuls nombres premiers.

---

### 🔵 Niveau Intermédiaire — L1/L2

**Démonstration.** Chaque facteur se développe en série géométrique (car $|p^{-s}|<1$ pour $\mathrm{Re}(s)>1$) :

$$\frac1{1-p^{-s}} = 1+p^{-s}+p^{-2s}+p^{-3s}+\cdots$$

En multipliant ces séries pour tous les premiers $p$ et en développant, chaque entier $n=\prod_p p^{v_p(n)}$ apparaît **exactement une fois** (unicité de la factorisation) :

$$\prod_p\left(1+p^{-s}+p^{-2s}+\cdots\right) = \sum_{n=1}^\infty n^{-s} = \zeta(s)$$

**Vérification numérique (recalculée, mpmath, produit tronqué sur les 46 premiers $<200$, $s=2$) :**

$$\prod_{p<200}\frac1{1-p^{-2}} \approx 1{,}644918 \qquad\text{vs}\qquad \zeta(2)=\frac{\pi^2}6\approx1{,}644934$$

écart $\approx1{,}6\times10^{-5}$ — convergence confirmée, quoique lente (produit sur nombre premier, pas sur entier).

---

### 🟠 Niveau Expert — L3/M1/ingénieur

**Reformulation logarithmique.** $\ln\zeta(s)=-\sum_p\ln(1-p^{-s})=\sum_p\sum_{k\ge1}\dfrac{p^{-ks}}k$ — cette double somme est le point de départ de la fonction $\psi$ de Tchebychev et de la formule explicite (Chapitre 14) : les zéros de $\zeta$ apparaissent alors comme des corrections oscillantes autour du terme principal $x$ dans le comptage des nombres premiers.

---

### 🔴 Niveau Très Expert / Chercheur — M2/doctorat

**Lien avec la structure multiplicative (Chapitre 3).** La décomposition module/argument de $`\mathbb{C}^*`$ ($`\mathbb{C}^*\cong\mathbb{R}_{>0}\times S^1`$) et l'unicité de la factorisation première ($`\mathbb{N}^*\cong\bigoplus_p\mathbb{N}`$, somme directe indexée par les premiers) sont deux instances de la même idée : une structure multiplicative se décompose en facteurs indépendants. Le produit d'Euler *est* cette décomposition appliquée à $`\zeta`$.

---

> **📐 Exemple numérique**
>
> Produit sur 5 premiers seulement ($2,3,5,7,11$) : $\approx1{,}608344$ — encore loin de $\zeta(2)$. Sur 46 premiers ($<200$) : $\approx1{,}644918$, écart $1{,}6\times10^{-5}$ — convergence lente mais confirmée.

> **⚠️ Piège / limite**
>
> Le produit n'est valable que pour $\mathrm{Re}(s)>1$ (même domaine que la série de départ, Chapitre 1) — ce n'est pas un outil de prolongement analytique. On ne peut **pas** lire directement la position des zéros de $\zeta$ sur le produit : dans son domaine de validité, chaque facteur est non nul, donc le produit ne s'annule jamais — cohérent avec l'absence de zéros pour $\sigma>1$ (démontrée, pas conjecturale).

> **🔗 Lien avec le LAB**
>
> C'est la justification théorique profonde du lien entre les zéros de $\zeta$ (calculés par le LAB) et la distribution des nombres premiers — matérialisée au Chapitre 14 par la formule explicite de Riemann-von Mangoldt.

## Schéma — Convergence du produit d'Euler

![Convergence du produit d'Euler tronqué vers ζ(2)](https://raw.githubusercontent.com/hprzeta/Riemann_Lab/Riemann_Lab_IA/cours/figures/ch13_produit_euler.png)

*Source éditable : [figures/ch13_produit_euler.svg](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/cours/figures/ch13_produit_euler.svg).*

---

[← Chapitre 12](Formation-Zeta-HR-Ch12) · [Sommaire](Formation-Zeta-HR) · [Chapitre 14 →](Formation-Zeta-HR-Ch14)

---

*Mis à jour le 14 novembre 2026 — hprzeta — [github.com/hprzeta/Riemann_Lab](https://github.com/hprzeta/Riemann_Lab)*

**Nombre de lignes du fichier : 77**
