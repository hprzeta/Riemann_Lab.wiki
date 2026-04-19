## Théorie rapide

### 1- La fonction $\zeta(s)$ zêta de Riemann

**Définition:**

$$\zeta(s) = \sum_{n=1}^{\infty} \tfrac{1}{n^s}$$

Où $s = \left( \sigma + it\right)$, est un **nombre complexe** tel que ($\sigma$ = partie réelle, $t$ = partie imaginaire)
avec $\sigma$, $t$ $\in \mathbb{R}$ et $i$ = Imaginaire pure tel que **$i^2$=−1**

> Définie pour $\text{Re}(s) > 1$, puis étendue par prolongement analytique.

> Exemple concret : Si s=2 (réel) :

> $\zeta(2) = 1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \cdots = \tfrac{6}{(\pi)^2} \approx 1.6449$

> C'est le célèbre problème de Bâle résolu par Euler en 1734.

> Euler a montré que $\zeta(s)=0$ pour $s$= −2,−4,−6,… (zéros triviaux).

> Mais Riemann a découvert d'autres zéros mystérieux.

---

### La Droite Critique et les Zéros Non-Triviaux

Les zéros non triviaux de $\zeta(s)$ se situent dans la **bande critique** :

$$0 < \text{Re}(s) < 1$$

> Hypothèse de Riemann : Tous ces zéros vérifient $\text{Re}(s) = \tfrac{1}{2}$ — C'est la *droite critique*.

> $\zeta(s)$ sur la droite critique s'écrit : $\zeta \left(\tfrac{1}{2} + it\right)$

---

### 2- La fonction $Z(t)$ de Hardy-Riemann

**Définition:**

$$Z(t) = e^{i\theta(t)} \cdot \zeta \left(\tfrac{1}{2} + it\right) \in \mathbb{R}$$

### Propriétés fondamentales

| Propriété | Énoncé |
|-----------|--------|
| Réalité | $Z(t) \in \mathbb{R}$ pour tout $t \in \mathbb{R}$ |
| Zéros | $Z(t) = 0 \iff \zeta \left(\tfrac{1}{2}+it\right) = 0$ |

Pour trouver les zéros Non-Triviaux:

> La fonction **$Z(t)$** est définie pour travailler sur la droite critique $\text{σ} = \tfrac{1}{2}$

> Plus pratique à exploiter, où **$θ(t)$** est choisi pour que **$Z(t)$** soit réelle quand $\zeta \left(\frac{1}{2}+it\right)$ est sur la droite critique.

- $Z(t)$ est **réelle**, ce qui permet de capter les **changements de signe**.
- Chaque changement de signe $\leftrightarrow$ un zéro de $\zeta$ sur la droite critique.
- Du coup, au lieu de chercher quand un nombre complexe vaut zéro (ce qui est dur), on cherche quand **$Z(t)$** change de signe — ce qui est beaucoup plus simple à calculer et à visualiser.

> Grâce à la propriété de réalité, on peut détecter les zéros par **changement de signe** : si $Z(a) > 0$ et $Z(b) < 0$, le **Théorème des Valeurs Intermédiaires (TVI)** garantit l'existence d'un zéro dans l'intervalle $]a, b[$.

---

### 3- La fonction $\theta(t)$ thêta de Riemann-Siegel

**Définition :**

$$\theta(t) = \text{Im}\ \left[\ln \Gamma\ \left(\sigma + it\right)\right] - \frac{t}{2}\ln(\pi)$$

**Rôle :** c'est la « phase » de $\zeta\ \left(\tfrac{1}{2} + it\right)$.

La fonction **θ(t)** est simplement un angle (une phase) qui dépend d'un nombre réel t.

Autrement dit, **θ(t)** mesure de combien l'angle a tourné à l'instant t.

On l'utilise pour "redresser" la fonction zêta et la rendre plus facile à analyser.

> En multipliant $\zeta$ par $e^{i\theta}$, on annule la partie imaginaire et on obtient une fonction **réelle** $Z(t)$.

**▶ Visualisation interactive :** [Ouvrir en plein écran](https://hprzeta.github.io/Riemann_Lab/docs/animation_theta.html)

<iframe src="https://hprzeta.github.io/Riemann_Lab/docs/animation_theta.html" width="100%" height="460" frameborder="0" style="border-radius:6px; border:1px solid #30363d; display:block; margin:0.5rem 0 1rem;"></iframe>

> **$\theta(t)$** permet de réécrire la fonction **$\zeta \left(\frac{1}{2}+it\right)$** de Riemann sous une forme plus simple puisque **$\theta(t)$** "enlève la rotation" du nombre complexe **$\zeta$** qui tourne à mesure que **$\theta(t)$** augmente avec **$t$**.

> Exemple concret:

> $\zeta \left(\frac{1}{2} + it\right) = e^{-i\theta(t)} \cdot Z(t)$

**Notation1 :** $\text{Im}\ \left[\ln \Gamma\ \left(\sigma + it\right)\right]$ dans **$\theta(t)$**

- $\Gamma$ — fonction Gamma (généralisation de la factorielle aux réels)
- $\text{Im}[...]$ — partie imaginaire d'un nombre complexe
- $\ln$ — logarithme de la fonction Gamma

Cette notation est la partie imaginaire d'un logarithme de Gamma où la fonction $\Gamma$ est une généralisation de la factorielle !.

> Exemple concret : Si $\Gamma$ =1, 2, 3, 4 (réel) :

> $\Gamma(1)$ = 1, $\Gamma(2)$ = 1, $\Gamma(3)$ = 2, $\Gamma(4)$ = 6 ...

> En gros, $\Gamma(n)= (n−1)!$ pour les entiers.

Mais ici, on l'évalue en un nombre complexe : $\sigma$ + $it$.

> Capture la rotation due à la fonction Gamma.

**Notation2 :** $\frac{t}{2}\ln\pi$ dans **$\theta(t)$**

- Une correction logarithmique

> Corrige la dérive de phase liée à π. Ce terme soustrait une quantité qui grandit doucement avec t. Il compense la "croissance" naturelle de la phase $\theta(t)$ quand t augmente.

---

## 🔗 Lien crucial : Factorielle ↔ Gamma ↔ Zêta de Riemann

### La relation fondamentale

$$\boxed{\Gamma(n+1) = n! \quad \text{pour } n \in \mathbb{N}}$$

### Pourquoi Γ et pas ! pour les complexes ?

La factorielle $n!$ n'est définie que pour $n$ entier positif. **Euler** a trouvé la fonction $\Gamma(z)$ qui :

1. **Interpolle** la factorielle : $\Gamma(n+1) = n!$
2. **Prolonge** aux nombres complexes (sauf pôles en $0, -1, -2, \ldots$)
3. **Apparaît** dans l'équation fonctionnelle de $\zeta(s)$ !

---

### Dans l'équation fonctionnelle de $\zeta(s)$

$$\pi^{-s/2} \Gamma\left(\frac{s}{2}\right) \zeta(s) = \pi^{-(1-s)/2} \Gamma\left(\frac{1-s}{2}\right) \zeta(1-s)$$

**Le rôle de Γ** : "Complète" $\zeta(s)$ pour donner la symétrie parfaite $\xi(s) = \xi(1-s)$.

---

### La fonction ξ complétée

$$\xi(s) = \underbrace{\frac{1}{2} s(s-1)}_{\text{élimine pôles}} \underbrace{\pi^{-s/2} \Gamma\left(\frac{s}{2}\right)}_{\text{facteur "gamma"}} \zeta(s)$$

C'est ce facteur gamma qui **"tord"** le plan complexe pour révéler la symétrie cachée de Riemann !
