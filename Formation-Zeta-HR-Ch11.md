[← Chapitre 10](Formation-Zeta-HR-Ch10) · [Sommaire](Formation-Zeta-HR) · [Chapitre 12 →](Formation-Zeta-HR-Ch12)

# Chapitre 11 — Prolongement analytique & équation fonctionnelle

*Sources fusionnées : DeepSeek (Msg 6), Grok (Bloc 10), Kimi (Screenshot 6). Fil conducteur : achève le prolongement de ζ à tout ℂ, entamé au Chapitre 6.*

## Formule clé

```math
\zeta(s) = 2^s\pi^{s-1}\sin\!\left(\frac{\pi s}{2}\right)\Gamma(1-s)\,\zeta(1-s)
```

**Statut : théorème prouvé** (Riemann, 1859).

---

### 🟢 Niveau Débutant — Lycée

Cette formule permet de calculer $\zeta(s)$ **partout**, même là où la série de départ ne veut rien dire, en la ramenant à une valeur de $\zeta$ là où la série *fonctionne* ($\mathrm{Re}(1-s)>1$ quand $\mathrm{Re}(s)<0$).

---

### 🔵 Niveau Intermédiaire — L1/L2

**Valeurs remarquables (recalculées, mpmath dps=25).**

$$\zeta(-1) = -\frac1{12} = -0{,}08333\ldots \qquad \zeta(-3)=\frac1{120}=0{,}008333\ldots \qquad \zeta(-2)=0\ (\text{zéro trivial})$$

**Statut épistémique important :** $\zeta(-1)=-1/12$ est une valeur de **prolongement analytique**, rigoureusement démontrée — ce n'est **pas** la somme $1+2+3+\cdots$ au sens usuel (qui diverge). C'est un abus de langage fréquent mais mathématiquement incorrect de l'écrire ainsi.

---

### 🟠 Niveau Expert — L3/M1/ingénieur

**Démonstration (esquisse — fonction thêta et transformée de Mellin).** On pose $\theta(t)=\sum_{n=-\infty}^\infty e^{-\pi n^2t}$, qui vérifie (formule sommatoire de Poisson) $\theta(t)=t^{-1/2}\theta(1/t)$. En définissant $\Phi(s)=\int_0^\infty t^{s/2-1}\frac{\theta(t)-1}{2}dt = \pi^{-s/2}\Gamma(s/2)\zeta(s)$, on découpe l'intégrale en $[0,1]\cup[1,\infty)$, on applique le changement de variable $t\to1/t$ sur $[0,1]$ et l'équation fonctionnelle de $\theta$ : on obtient

```math
\Phi(s) = \frac1{s(s-1)} + \int_1^\infty\left(t^{s/2-1}+t^{(1-s)/2-1}\right)\frac{\theta(t)-1}2\,dt
```

expression manifestement **symétrique** en $`s\leftrightarrow1-s`$. D'où $`\Phi(s)=\Phi(1-s)`$, soit (après multiplication par $`\tfrac12s(s-1)`$) $`\xi(s)=\xi(1-s)`$ (Chapitre 12).

**Vérification numérique (dps=25, $s=3+2i$).** $\zeta(s)$ calculé directement et $2^s\pi^{s-1}\sin(\pi s/2)\Gamma(1-s)\zeta(1-s)$ calculé via la formule coïncident à $5\times10^{-26}$ près.

---

### 🔴 Niveau Très Expert / Chercheur — M2/doctorat

**Conséquences structurelles.** $\zeta$ est méromorphe sur $\mathbb{C}$ entier, avec un **unique** pôle simple en $s=1$ (résidu 1). Les **zéros triviaux** ($s=-2,-4,-6,\ldots$) proviennent des pôles de $\Gamma(s/2)$ dans l'équation ; les **zéros non triviaux** sont confinés à la bande $0<\mathrm{Re}(s)<1$ — c'est dans cette bande que vit toute la difficulté de l'Hypothèse de Riemann (Chapitres 12 et 14).

---

> **📐 Exemple numérique**
>
> $\zeta(-1)=-1/12$, $\zeta(-3)=1/120$, $\zeta(-2)=0$ (recalculés directement). Équation fonctionnelle vérifiée en $s=3+2i$ à $5\times10^{-26}$ près.

> **⚠️ Piège / limite**
>
> Ne jamais écrire « $1+2+3+\cdots=-1/12$ » sans préciser qu'il s'agit d'un prolongement analytique, pas d'une somme au sens usuel — la série diverge réellement. Beaucoup d'erreurs viennent aussi de l'oubli du facteur $\pi^{-s/2}\Gamma(s/2)$, qui déforme la distribution apparente des zéros si on manipule $\zeta$ seule sans lui.

> **🔗 Lien avec le LAB**
>
> L'équation fonctionnelle est un **test de non-régression** direct : après toute modification du code de calcul de $\zeta$, vérifier $\xi(s)-\xi(1-s)\approx0$ (à $10^{-10}$ près ou mieux) sur une grille de $s$ dans la bande $-5<\sigma<6$ permet de détecter un bug immédiatement.

## Schéma — Symétrie miroir de l'équation fonctionnelle

![Symétrie ξ(s)=ξ(1-s) autour de la droite σ=1/2](https://raw.githubusercontent.com/hprzeta/Riemann_Lab/Riemann_Lab_IA/cours/figures/ch11_symetrie_miroir.png)

*Source éditable : [figures/ch11_symetrie_miroir.svg](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/cours/figures/ch11_symetrie_miroir.svg).*

---

[← Chapitre 10](Formation-Zeta-HR-Ch10) · [Sommaire](Formation-Zeta-HR) · [Chapitre 12 →](Formation-Zeta-HR-Ch12)

---

*Mis à jour le 14 novembre 2026 — hprzeta — [github.com/hprzeta/Riemann_Lab](https://github.com/hprzeta/Riemann_Lab)*

**Nombre de lignes du fichier : 79** — mis à jour le 8 décembre 2026 (formules protégées pour le rendu GitHub)
