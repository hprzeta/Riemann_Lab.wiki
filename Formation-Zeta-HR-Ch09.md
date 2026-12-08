[← Chapitre 8](Formation-Zeta-HR-Ch08) · [Sommaire](Formation-Zeta-HR) · [Chapitre 10 →](Formation-Zeta-HR-Ch10)

# Chapitre 9 — Singularités, pôles, résidus (ordre 2, 3, n)

*Sources fusionnées : Grok (Bloc 14-20), DeepSeek (Msg1), Perplexity (Parties VI-VIII). Fil conducteur : outil concret pour compter les zéros de ζ (Chapitre 14).*

## Formule clé

```math
\oint_\gamma f(z)\,dz = 2\pi i\sum_k \mathrm{Res}_{z_k}f, \qquad \mathrm{Res}_{z_0}f = \frac{1}{(n-1)!}\lim_{z\to z_0}\frac{d^{n-1}}{dz^{n-1}}\Big[(z-z_0)^n f(z)\Big]
```

**Statut : théorème prouvé.**

---

### 🟢 Niveau Débutant — Lycée

Une **singularité** est un point où une fonction « explose » (division par zéro). Un **résidu** est un nombre qui capture, précisément, la force de cette explosion — c'est la seule information que « voit » un contour qui l'entoure.

---

### 🔵 Niveau Intermédiaire — L1/L2

**Démonstration complète.** Si $f$ a un pôle d'ordre $n$ en $z_0$, son développement de Laurent est $f(z)=\sum_{k=-n}^{\infty}a_k(z-z_0)^k$. Posons $g(z)=(z-z_0)^nf(z)$, holomorphe en $z_0$ (la singularité a été « effacée ») :

$$g(z) = a_{-n} + a_{-n+1}(z-z_0)+\cdots+a_{-1}(z-z_0)^{n-1}+a_0(z-z_0)^n+\cdots$$

Le coefficient de $(z-z_0)^{n-1}$ dans $g$ est exactement $a_{-1}$ (le résidu cherché). Or, par la formule de Taylor, ce coefficient vaut aussi $g^{(n-1)}(z_0)/(n-1)!$. D'où :

$$\mathrm{Res}_{z_0}f = a_{-1} = \frac{g^{(n-1)}(z_0)}{(n-1)!} = \frac{1}{(n-1)!}\lim_{z\to z_0}\frac{d^{n-1}}{dz^{n-1}}\Big[(z-z_0)^nf(z)\Big]$$

Le théorème des résidus lui-même s'obtient en décomposant le contour en petits cercles autour de chaque pôle (les chemins de liaison s'annulant deux à deux) et en appliquant le lemme des puissances $`\oint(z-z_0)^k\,dz=2\pi i`$ si $k=-1$, $0$ sinon.

---

### 🟠 Niveau Expert — L3/M1/ingénieur

**Trois exemples gradués, recalculés (mpmath, exact/dps=25) :**

| Fonction | Ordre | Résidu | Valeur |
|---|---|---|---|
| $1/(z^2-1)$ en $z=1$ | 1 | $\lim(z-1)f(z)$ | $1/2$ |
| $1/(z^2-1)$ en $z=-1$ | 1 | $\lim(z+1)f(z)$ | $-1/2$ |
| $\cos(z)/(z-\pi/2)^2$ en $z=\pi/2$ | 2 | $\lim\frac{d}{dz}\cos z$ | $-\sin(\pi/2)=-1$ |
| $e^z/(z-1)^3$ en $z=1$ | 3 | $\tfrac12\lim\frac{d^2}{dz^2}e^z$ | $e/2\approx1{,}359141$ |

---

### 🔴 Niveau Très Expert / Chercheur — M2/doctorat

**Contre-exemple canonique — singularité essentielle.** $f(z)=e^{1/z}$ en $z_0=0$ : son développement est $`e^{1/z}=\sum_{k=0}^\infty \dfrac{1}{k!\,z^k} = 1+\dfrac1z+\dfrac1{2!z^2}+\cdots`$ — une **infinité** de puissances négatives non nulles. Aucun $n$ ne peut « nettoier » $f$ (le produit $z^n e^{1/z}$ reste explosif pour tout $n$ fini), donc la formule dérivée est **inapplicable**. Le résidu se lit néanmoins directement : c'est le coefficient de $1/z$, soit $\mathrm{Res}_{z=0}e^{1/z}=1$.

**Autres pièges.** Si le contour passe **sur** un pôle, l'intégrale devient une valeur principale de Cauchy (le théorème classique ne s'applique plus tel quel). L'**orientation** compte : un contour parcouru dans le sens horaire change le signe du résultat.

---

> **📐 Exemple numérique**
>
> Quatre résidus recalculés (voir tableau) : $\pm1/2$ (ordre 1), $-1$ (ordre 2), $e/2\approx1{,}359141$ (ordre 3). Singularité essentielle $e^{1/z}$ en $0$ : résidu $=1$, obtenu par lecture directe du développement de Laurent — **pas** par la formule des pôles.

> **⚠️ Piège / limite**
>
> Ne jamais appliquer la formule des pôles à une **singularité essentielle** (contre-exemple $e^{1/z}$ ci-dessus). Vérifier toujours l'ordre exact avant de dériver (oublier le facteur $1/(n-1)!$ est l'erreur la plus fréquente). Un pôle **sur** le contour rend l'intégrale mal définie sans régularisation.

> **🔗 Lien avec le LAB**
>
> Les résidus de $\zeta'/\zeta$ valent exactement l'**ordre de multiplicité** de chaque zéro de $\zeta$ (démontré au Chapitre 14) : c'est le mécanisme exact qui permet de *compter* les zéros par une intégrale de contour — fondement théorique direct de `valider_turing()` et de la formule de Riemann-von Mangoldt $N(T)$ utilisées par le LAB.

## Schéma — Contour et pôles multiples

![Contour entourant trois pôles z1, z2, z3, un pôle hors contour ignoré](https://raw.githubusercontent.com/hprzeta/Riemann_Lab/Riemann_Lab_IA/cours/figures/ch09_residus_poles.png)

*Source éditable : [figures/ch09_residus_poles.svg](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/cours/figures/ch09_residus_poles.svg).*

---

[← Chapitre 8](Formation-Zeta-HR-Ch08) · [Sommaire](Formation-Zeta-HR) · [Chapitre 10 →](Formation-Zeta-HR-Ch10)

---

*Mis à jour le 12 novembre 2026 — hprzeta — [github.com/hprzeta/Riemann_Lab](https://github.com/hprzeta/Riemann_Lab)*

**Nombre de lignes du fichier : 84** — mis à jour le 8 décembre 2026 (formules protégées pour le rendu GitHub)
