[← Chapitre 1](Formation-Zeta-HR-Ch01) · [Sommaire](Formation-Zeta-HR) · [Chapitre 3 →](Formation-Zeta-HR-Ch03)

# Chapitre 2 — Critère série ↔ intégrale

*Sources fusionnées : Kimi (Screenshot 2), Grok (Bloc 2-3), DeepSeek. Fil conducteur : cette démonstration rigoureuse justifie le résultat admis au Chapitre 1 (convergence de $`\sum n^{-\sigma}`$ ssi $`\sigma>1`$).*

## Formule clé

$$\int_1^{\infty} \frac{dx}{x^\alpha} = \frac{1}{\alpha-1} \quad (\alpha>1), \qquad\text{diverge pour } \alpha\le 1$$

---

### 🟢 Niveau Débutant — Lycée

Idée visuelle : on empile des rectangles de largeur 1 et de hauteur $1/n^\alpha$, côte à côte. Leur aire totale, c'est la somme de la série. Si l'aire sous la courbe $y=1/x^\alpha$ (l'intégrale) est finie, l'aire des rectangles l'est aussi — et réciproquement.

**Exemple numérique simple.** Pour $\alpha=2$ :
$$\int_1^{100}\frac{dx}{x^2} = 1-\frac{1}{100} = 0{,}99 \qquad\text{(aire presque égale à 1, même à l'infini)}$$
Pour $\alpha=1$ :
$$\int_1^{100}\frac{dx}{x} = \ln(100) \approx 4{,}605 \qquad\text{(et ça continue de grandir sans borne jusqu'à l'infini)}$$

---

### 🔵 Niveau Intermédiaire — L1/L2

**Démonstration rigoureuse (encadrement).** Soit $f(x)=x^{-\alpha}$, positive et **décroissante** sur $[1,+\infty[$. Pour tout entier $n\ge1$ et tout $x\in[n,n+1]$ : $f(n+1)\le f(x)\le f(n)$ (décroissance). En intégrant sur $[n,n+1]$ :

```math
f(n+1) \le \int_n^{n+1} f(x)\,dx \le f(n)
```

En sommant pour $n=1,\dots,N$, on obtient l'encadrement classique :

```math
\int_1^{N+1} f(x)\,dx \;\le\; \sum_{n=1}^{N} f(n) \;\le\; f(1) + \int_1^{N} f(x)\,dx
```

**Calcul de la primitive** de $x^{-\alpha}$ :

```math
\int_1^{X} x^{-\alpha}\,dx = \left[\frac{x^{1-\alpha}}{1-\alpha}\right]_1^{X} = \frac{X^{1-\alpha}-1}{1-\alpha}
```

- **$\alpha>1$** : $1-\alpha<0$, donc $X^{1-\alpha}\to 0$ quand $X\to\infty$ ⟹ l'intégrale converge vers $\dfrac{1}{\alpha-1}$ ⟹ **la série converge**.
- **$\alpha=1$** : $\int_1^X dx/x = \ln X \to +\infty$ ⟹ **la série harmonique diverge**.
- **$\alpha<1$** : $1-\alpha>0$, $X^{1-\alpha}\to+\infty$ ⟹ **diverge**.

En passant à la limite $N\to\infty$ dans l'encadrement (cas $\alpha>1$), on obtient un encadrement de $\zeta(\alpha)$ lui-même :

```math
\frac{1}{\alpha-1} \;\le\; \zeta(\alpha) \;\le\; \frac{\alpha}{\alpha-1}
```

**Exemple numérique (recalculé, mpmath dps=20).** Pour $\alpha=2$, $N=10$ :

$$\sum_{n=1}^{10}\frac{1}{n^2} \approx 1{,}549768, \qquad \int_1^{11}\frac{dx}{x^2}=\frac{10}{11}\approx0{,}909091, \qquad 1+\int_1^{10}\frac{dx}{x^2}=1{,}9$$

On vérifie bien $0{,}909091 \le 1{,}549768 \le 1{,}9$ : l'encadrement fonctionne, et se resserre quand $N\to\infty$ vers $1\le\zeta(2)\le2$ (la vraie valeur, $\zeta(2)=\pi^2/6\approx1{,}644934$, y est bien contenue).

---

### 🟠 Niveau Expert — L3/M1/ingénieur

**Développement asymptotique (Euler-Maclaurin).** Le cas $\alpha=1$ (série harmonique) admet un développement précis :

```math
H_N = \sum_{n=1}^{N}\frac{1}{n} = \ln N + \gamma + \frac{1}{2N} - \frac{1}{12N^2} + O\!\left(\frac1{N^4}\right)
```

où $\gamma\approx0{,}5772156649$ est la **constante d'Euler-Mascheroni** (recalculée, dps=20).

**Exemple numérique.** Pour $N=10^7$ :

$$H_{10^7} \approx \ln(10^7) + \gamma + \frac{1}{2\cdot10^7} \approx 16{,}695311$$

**Lien avec la transformée de Mellin (teaser Chapitre 10).** En partant de $1/(e^x-1)=\sum_{n\ge1}e^{-nx}$ (série géométrique, $x>0$) et de $`\int_0^\infty x^{s-1}e^{-nx}\,dx=\Gamma(s)/n^s`$ (changement de variable $u=nx$ dans la définition de $\Gamma$), on somme sur $n$ et on obtient, pour $\mathrm{Re}(s)>1$ :

```math
\Gamma(s)\,\zeta(s) = \int_0^\infty \frac{x^{s-1}}{e^x-1}\,dx
```

C'est une seconde façon — indépendante de l'encadrement rectangles/aire — de voir $\zeta(s)$ comme une intégrale : elle prépare directement le rôle du facteur $\Gamma$ dans l'équation fonctionnelle (chapitres 10-11).

---

### 🔴 Niveau Très Expert / Chercheur — M2/doctorat

**Pourquoi ce critère ne s'étend PAS à la bande critique.** Le critère de comparaison série/intégrale exige que $`f`$ soit **positive et décroissante** — une hypothèse purement réelle. Sur la droite $`\sigma`$ fixé $`\le1`$ avec $`t\ne0`$, les termes de $`\zeta(\sigma+it)=\sum n^{-\sigma}e^{-it\ln n}`$ **oscillent** en phase (chapitre 1) : il n'existe aucune fonction réelle positive décroissante à comparer. Ce critère élémentaire ne peut donc *jamais* servir à étudier la convergence — ni même à donner un sens — à $`\zeta(s)`$ dans la bande critique. C'est précisément pour cela que les chapitres 6 (fonction $`\eta`$), 10 (Stirling/$`\Gamma`$) et 11 (équation fonctionnelle) sont nécessaires : ils substituent au critère réel des outils d'analyse complexe.

**Développement d'Euler-Maclaurin général.** Pour $\alpha\ne1$ :

```math
\sum_{n=1}^{N}\frac{1}{n^\alpha} = \frac{N^{1-\alpha}}{1-\alpha} + \zeta(\alpha) + \frac{1}{2N^\alpha} + \sum_{k=1}^{m}\frac{B_{2k}}{(2k)!}\,\frac{\Gamma(\alpha+2k-1)}{\Gamma(\alpha)}\,\frac{1}{N^{\alpha+2k-1}} + R_m
```

où $B_{2k}$ sont les nombres de Bernoulli. **Piège asymptotique :** ce développement est une série **divergente** (asymptotique, non convergente) — il faut tronquer au terme optimal, jamais sommer indéfiniment (même mécanisme qu'au chapitre 10 pour la série de Stirling).

---

> **📐 Exemple numérique**
>
> $\alpha=2$, $N=10$ : $\sum_{1}^{10}n^{-2}\approx1{,}549768$, encadré par $10/11\approx0{,}909091$ et $1{,}9$. $\zeta(1{,}5)\approx2{,}612375$ (recalculé, mpmath dps=20) — série qui converge mais lentement ($\alpha$ proche de 1). $H_{10^7}\approx16{,}695311$.

> **⚠️ Piège / limite**
>
> Le critère exige $f$ **positive ET décroissante**. Il ne s'applique **pas** à $\zeta(\sigma+it)$ pour $t\ne0$ : les termes oscillent, aucune comparaison réelle n'est possible — on ne peut **pas** en déduire quoi que ce soit sur $\zeta$ dans la bande critique par ce moyen. Second piège : le développement d'Euler-Maclaurin est une série asymptotique *divergente* — sommer trop de termes dégrade le résultat.

> **🔗 Lien avec le LAB**
>
> Ce critère élémentaire fixe la limite théorique de toute sommation directe : au-delà, le LAB doit basculer sur des méthodes de prolongement (Riemann-Siegel, Illinois). C'est le même principe qui motive le seuil `T_SEUIL_ILLINOIS_C = 300` du projet : pour $t<300$ (moins de 7 termes Riemann-Siegel significatifs), un fallback mpmath haute précision reste légitime, exactement comme ici la validité du critère dépend d'un seuil ($\alpha>1$).

## Schéma — Comparaison rectangles / aire sous la courbe

![Comparaison série/intégrale pour f(x)=1/x², rectangles encadrant l'aire](https://raw.githubusercontent.com/hprzeta/Riemann_Lab/Riemann_Lab_IA/cours/figures/ch02_serie_integrale.png)

*Source éditable : [figures/ch02_serie_integrale.svg](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/cours/figures/ch02_serie_integrale.svg). Les rectangles de hauteur $`1/n^2`$ (série) encadrent l'aire sous la courbe $`1/x^2`$ (intégrale) : les deux ont la même nature de convergence.*

---

[← Chapitre 1](Formation-Zeta-HR-Ch01) · [Sommaire](Formation-Zeta-HR) · [Chapitre 3 →](Formation-Zeta-HR-Ch03)

---

*Mis à jour le 14 novembre 2026 — hprzeta — [github.com/hprzeta/Riemann_Lab](https://github.com/hprzeta/Riemann_Lab)*

**Nombre de lignes du fichier : 126** — mis à jour le 8 décembre 2026 (formules protégées pour le rendu GitHub)
