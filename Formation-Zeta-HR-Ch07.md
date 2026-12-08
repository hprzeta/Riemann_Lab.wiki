[← Chapitre 6](Formation-Zeta-HR-Ch06) · [Sommaire](Formation-Zeta-HR) · [Chapitre 8 →](Formation-Zeta-HR-Ch08)

# Chapitre 7 — Chemins, contours, intégrale de contour

*Sources fusionnées : Perplexity (Parties III-IV). Fil conducteur : outil géométrique nécessaire au théorème de Cauchy (Chapitre 8) et des résidus (Chapitre 9).*

## Formule clé

```math
\int_{\gamma} f(z)\,dz = \int_a^b f(\gamma(t))\,\gamma'(t)\,dt
```

**Statut : définition** (l'intégrale de contour) **et théorèmes prouvés** (linéarité, invariance par reparamétrisation).

---

### 🟢 Niveau Débutant — Lycée

Un chemin $\gamma$ est une trajectoire dans le plan complexe : à chaque instant $t\in[a,b]$ correspond un point $\gamma(t)$. Intégrer $f$ le long de $\gamma$, c'est transformer une intégrale « sur une courbe » en une intégrale réelle ordinaire, via le paramètre $t$.

---

### 🔵 Niveau Intermédiaire — L1/L2

**Exemple : le cercle unité.** $\gamma(t)=e^{it}$, $0\le t\le2\pi$. Dérivée : $\gamma'(t)=ie^{it}$. Longueur :

```math
L(\gamma) = \int_0^{2\pi}|\gamma'(t)|\,dt = \int_0^{2\pi}|ie^{it}|\,dt = \int_0^{2\pi}1\,dt = 2\pi
```

(car $|ie^{it}|=|i|\cdot|e^{it}|=1\cdot1=1$, chapitre 5).

**Cas d'une primitive.** Si $F'(z)=f(z)$ sur un ouvert contenant $\gamma$ :

```math
\int_\gamma f(z)\,dz = F(\gamma(b))-F(\gamma(a))
```

Pour un chemin **fermé** ($`\gamma(a)=\gamma(b)`$) où $`F`$ existe globalement : $`\oint_\gamma f(z)\,dz=0`$.

---

### 🟠 Niveau Expert — L3/M1/ingénieur

**Primitive locale ≠ primitive globale.** $f(z)=1/z$ admet une primitive locale ($\log z$) sur tout disque évitant $0$, mais **aucune primitive globale** sur $\mathbb{C}^*$ (le logarithme complexe est multivalué — chapitre 4, non-injectivité de $e^{i\theta}$). Conséquence :

$$\oint_{|z|=1} \frac{dz}{z} = 2\pi i \ne 0$$

**Vérification numérique directe (mpmath.quad, intégration réelle du paramètre $t$, dps=25) :**

```math
\oint_{|z|=1}\frac{dz}{z} \approx (-1{,}2\times10^{-33}) + 6{,}283185307\,i \qquad(\text{soit } 2\pi i \text{ à } 10^{-33}\text{ près})
```

---

### 🔴 Niveau Très Expert / Chercheur — M2/doctorat

**Lien avec les coupures de branche.** L'absence de primitive globale pour $1/z$ est le symptôme direct de la non-injectivité de $\theta\mapsto e^{i\theta}$ (chapitre 4) : $\log z$ n'est bien défini qu'après le choix d'une **détermination** (coupure). Le contour de Hankel (chapitre 11) exploite précisément *deux* déterminations différentes de part et d'autre d'une coupure pour obtenir le prolongement de $\zeta$ par une intégrale unique.

---

> **📐 Exemple numérique**
>
> Cercle unité : longueur $L=2\pi$. $\oint_{|z|=1}dz/z$ recalculé numériquement (intégration directe du paramètre réel, dps=25) $\approx 6{,}283185307i = 2\pi i$, à $10^{-33}$ près.

> **⚠️ Piège / limite**
>
> Une primitive **locale** (valable sur un petit disque) n'implique pas l'existence d'une primitive **globale** sur tout le domaine — c'est exactement ce qui distingue $1/z$ (pas de primitive globale sur $\mathbb{C}^*$) d'une fonction comme $z^2$ (primitive globale $z^3/3$ sur $\mathbb{C}$ entier).

> **🔗 Lien avec le LAB**
>
> La paramétrisation $z=e^{i\theta}$ est la brique géométrique utilisée pour transformer des intégrales trigonométriques réelles en intégrales de contour, et prépare directement le contour rectangulaire utilisé au Chapitre 14 pour compter les zéros via le principe de l'argument.

## Schéma — Contour paramétré

![Cercle unité paramétré γ(t)=e^{it}, sens positif](https://raw.githubusercontent.com/hprzeta/Riemann_Lab/Riemann_Lab_IA/cours/figures/ch07_contour_parametre.png)

*Source éditable : [figures/ch07_contour_parametre.svg](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/cours/figures/ch07_contour_parametre.svg).*

---

[← Chapitre 6](Formation-Zeta-HR-Ch06) · [Sommaire](Formation-Zeta-HR) · [Chapitre 8 →](Formation-Zeta-HR-Ch08)

---

*Mis à jour le 14 novembre 2026 — hprzeta — [github.com/hprzeta/Riemann_Lab](https://github.com/hprzeta/Riemann_Lab)*

**Nombre de lignes du fichier : 89** — mis à jour le 8 décembre 2026 (formules protégées pour le rendu GitHub)
