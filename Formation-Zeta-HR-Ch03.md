[← Chapitre 2](Formation-Zeta-HR-Ch02) · [Sommaire](Formation-Zeta-HR) · [Chapitre 4 →](Formation-Zeta-HR-Ch04)

# Chapitre 3 — Nombres complexes : module & argument

*Sources fusionnées : Perplexity (Partie I), Grok (Bloc 5). Fil conducteur : prépare la formule d'Euler (Chapitre 4) et le module de $`n^{-s}`$ (Chapitre 5).*

## Formule clé

$$z = x+iy = r(\cos\theta+i\sin\theta), \qquad r=|z|=\sqrt{x^2+y^2},\quad \theta=\arg(z)$$

---

### 🟢 Niveau Débutant — Lycée

Un nombre complexe $z=x+iy$ est un **point du plan** : $x$ (partie réelle) est la position horizontale, $y$ (partie imaginaire) la position verticale. Le **module** $|z|$ est simplement sa distance à l'origine — comme une distance à vol d'oiseau sur une carte.

**Exemple numérique.** $z=3+4i$ : par Pythagore,

$$|z| = \sqrt{3^2+4^2} = \sqrt{9+16} = \sqrt{25} = 5$$

(le triangle 3-4-5, bien connu).

---

### 🔵 Niveau Intermédiaire — L1/L2

**Forme trigonométrique (polaire).** Si $r=|z|$ et $\theta$ est l'angle entre l'axe réel positif et le vecteur $Oz$ :

$$x = r\cos\theta, \qquad y = r\sin\theta \quad\Longrightarrow\quad z = r(\cos\theta+i\sin\theta)$$

L'angle $\theta$ s'appelle l'**argument** de $z$, noté $\arg(z)$. Il se calcule via $\tan\theta=y/x$ (avec attention au quadrant).

**Exemple numérique.** $\arg(1+i)$ : $x=y=1$, donc $\theta=\pi/4$ (45°) — vérifié : $\cos(\pi/4)=\sin(\pi/4)=\tfrac{\sqrt2}{2}$, et $r\cdot\tfrac{\sqrt2}{2}=1 \Rightarrow r=\sqrt2=|1+i|$. ✓

**Règle de multiplication (admise ici, démontrée au chapitre 4 via la formule d'Euler) :**

```math
|z_1z_2| = |z_1|\,|z_2|, \qquad \arg(z_1z_2) = \arg(z_1)+\arg(z_2) \pmod{2\pi}
```

**Exemple numérique vérifié (mpmath, dps=20).** $z_1=1+2i$, $z_2=3-i$ :

$$z_1z_2 = (1+2i)(3-i) = 3 - i + 6i - 2i^2 = 3+5i+2 = 5+5i$$

$$|z_1|=\sqrt5\approx2{,}23607,\quad |z_2|=\sqrt{10}\approx3{,}16228,\quad |z_1|\cdot|z_2|=\sqrt{50}\approx7{,}07107=|z_1z_2|\ \checkmark$$

$$\arg(z_1)\approx1{,}10715,\quad \arg(z_2)\approx-0{,}32175,\quad \text{somme}\approx0{,}78540=\pi/4=\arg(5+5i)\ \checkmark$$

---

### 🟠 Niveau Expert — L3/M1/ingénieur

**Interprétation comme rotation.** Puisque $i=\cos(\pi/2)+i\sin(\pi/2)=e^{i\pi/2}$ (formule d'Euler, chapitre 4), multiplier un nombre complexe par $i$ effectue une **rotation de $90°$** dans le sens trigonométrique — c'est un cas particulier de la règle d'addition des arguments.

**Argument principal et non-unicité.** $\arg(z)$ n'est défini qu'à $2\pi$ près : on choisit une **détermination principale** $\theta\in(-\pi,\pi]$ par convention, mais $\theta+2k\pi$ ($k\in\mathbb{Z}$) désigne le même point. Cette ambiguïté oblige, dès qu'on manipule $\log z$ ou $z^s$ pour $z$ complexe (nécessaire pour $n^{-s}$, chapitre 1), à fixer une **coupure** (branch cut) — un choix arbitraire qui deviendra un piège central au chapitre 9 (contours) et au chapitre 11 (contour de Hankel).

---

### 🔴 Niveau Très Expert / Chercheur — M2/doctorat

**Structure de groupe.** L'application $`z\mapsto(|z|,\arg z)`$ identifie $`(\mathbb{C}^*,\times)`$ à $`(\mathbb{R}_{>0},\times)\times(\mathbb{R}/2\pi\mathbb{Z},+)`$ : tout nombre complexe non nul se factorise de façon unique en un **module** (groupe multiplicatif des réels positifs) et un **angle** (groupe additif du cercle). C'est cette décomposition multiplicative qui rend possible, au chapitre 13, le **produit d'Euler** $`\zeta(s)=\prod_p(1-p^{-s})^{-1}`$ : la factorisation unique d'un entier en facteurs premiers (structure multiplicative de $`\mathbb{N}^*`$) se traduit terme à terme via cette même décomposition module/argument appliquée à chaque facteur $`p^{-s}`$.

---

> **📐 Exemple numérique**
>
> $|3+4i|=5$ (Pythagore) ; $\arg(1+i)=\pi/4$. Produit vérifié : $(1+2i)(3-i)=5+5i$, avec $|z_1||z_2|=\sqrt{50}=|z_1z_2|$ et $\arg(z_1)+\arg(z_2)=\pi/4=\arg(z_1z_2)$ (calculs recalculés en précision arbitraire, mpmath dps=20).

> **⚠️ Piège / limite**
>
> 1. $\arg(z)$ n'est **pas unique** : deux angles qui diffèrent de $2\pi$ désignent le même point. La règle $\arg(z_1z_2)=\arg(z_1)+\arg(z_2)$ n'est vraie **qu'à $2\pi$ près**, pas comme égalité de réels.
> 2. Ne pas confondre la règle *multiplicative* ($|z_1z_2|=|z_1||z_2|$, exacte) avec l'inégalité *additive* ($|z_1+z_2|\le|z_1|+|z_2|$, inégalité triangulaire, égalité seulement si $z_1,z_2$ alignés de même sens).

> **🔗 Lien avec le LAB**
>
> Toute évaluation numérique de $\zeta(s)$ dans le pipeline (`mpmath.mpc`) repose sur cette décomposition module/argument. C'est aussi elle qui justifie, au chapitre 5, pourquoi la fonction $Z(t)$ de Hardy — en factorisant la phase globale $e^{i\theta(t)}$ — devient **réelle** : on sépare explicitement le module (information numérique utile) de l'argument (rotation qu'on choisit d'annuler).

## Schéma — Module et argument dans le plan complexe

![Module et argument de z=3+4i dans le plan complexe](https://raw.githubusercontent.com/hprzeta/Riemann_Lab/Riemann_Lab_IA/cours/figures/ch03_module_argument.png)

*Source éditable : [figures/ch03_module_argument.svg](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/cours/figures/ch03_module_argument.svg).*

---

[← Chapitre 2](Formation-Zeta-HR-Ch02) · [Sommaire](Formation-Zeta-HR) · [Chapitre 4 →](Formation-Zeta-HR-Ch04)

---

*Mis à jour le 14 novembre 2026 — hprzeta — [github.com/hprzeta/Riemann_Lab](https://github.com/hprzeta/Riemann_Lab)*

**Nombre de lignes du fichier : 92** — mis à jour le 8 décembre 2026 (formules protégées pour le rendu GitHub)
