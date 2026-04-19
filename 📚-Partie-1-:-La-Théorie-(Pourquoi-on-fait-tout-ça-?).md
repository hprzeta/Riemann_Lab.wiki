## Théorie rapide

### 1- La fonction $$\zeta(s)$$  zêta de Riemann
**Définition:**

 $$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s}$$

Où $S= \left( \sigma + it\right)$, est un **nombre complexe**  tel que ($\sigma$ = partie réelle, $it$  = partie imaginaire)  
avec $\sigma$, $t$ $\in \mathbb{R}$.

> Définie pour $\text{Re}(s) > 1$, puis étendue par prolongement analytique.

> Exemple concret : Si s=2  (réel) :

> $ζ(2)$ =1+ $\frac{1}{4}$ ​+ $\frac{1}{9}$ ​+ $\frac{1}{16}$ +⋯ = $\frac{6}{(\pi)^2}$ ≈1.6449 
   C'est le célèbre problème de Bâle résolu par Euler en 1734.

> Euler a montré que $\zeta(s)=0$  pour $s$=−2,−4,−6,…  (zéros triviaux). 

> Mais Riemann a découvert d'autres zéros mystérieux .

---

### La Droite Critique et les Zéros Non-Triviaux

Les zéros non triviaux de $\zeta(s)$ se situent dans la **bande critique** :

$$0 < \text{Re}(s) < 1$$

> Hypothèse de Riemann : tous ces zéros vérifient $\text{Re}(s) = \tfrac{1}{2}$ — C'est la *droite critique*.

> $\zeta(s)$ sur la  droite critique s'écrit :  $\zeta \left(\tfrac{1}{2} + it\right)$ 

---


### 2- La fonction $$Z(t)$$ de Hardy-Riemann

**Définition:**

$$Z(t) = e^{i\theta(t)} \cdot \zeta \left(\tfrac{1}{2} + it\right) \in \mathbb{R}$$

### Propriétés fondamentales

| Propriété | Énoncé |
|-----------|--------|
| Réalité | $Z(t) \in \mathbb{R}$ pour tout $t \in \mathbb{R}$ |
| Zéros | $Z(t) = 0 \iff \zeta \left(\tfrac{1}{2}+it\right) = 0$ |


Pour trouver les zéros Non-Trivisuax:

> La fonction  **$Z(t)$** est définie pour travailler sur la droite critique $\text{σ} = \tfrac{1}{2}$ 

> Plus pratique à exploiter, où **$θ(t)$** est choisi pour que **$Z(t)$** soit réelle quand 
  $\zeta \left(\tfrac{1}{2}+it\right)$  est sur la droite critique

> Ainsi:

- $Z(t)$ est **réelle**, ce qui permet de chercher ses **changements de signe**.
- Chaque changement de signe $\leftrightarrow$ un zéro de $\zeta$ sur la droite critique.

> Grâce à la propriété de réalité, on peut détecter les zéros par **changement de signe** : 
> si $Z(a) > 0$ et $Z(b) < 0$, le **Théorème des Valeurs Intermédiaires (TVI)** garantit l'existence d'un zéro dans l'intervalle $]a, b[$.

---

 
### 3- La fonction $\theta(t)$  thêta de Riemann-Siegel

**Définition :**

$$\theta(t) = \text{Im}\!\left[\ln \Gamma\!\left(\tfrac{1}{4} + \tfrac{it}{2}\right)\right] - \frac{t}{2}\ln(\pi)$$

**Rôle :** c'est la « phase » de $\zeta\!\left(\tfrac{1}{2} + it\right)$.

**θ(t)** est simplement un angle (une phase) qui dépend d'un nombre réel t. On l'utilise pour "redresser" la fonction zêta et la rendre plus facile à analyser.

> En multipliant $\zeta$ par $e^{i\theta}$, on annule la partie imaginaire et on obtient une fonction **réelle** $Z(t)$.


**Notations1 de :**  $$\text{Im}\!\left[\ln \Gamma\!\left(\tfrac{1}{4} + \frac{it}{2}\right)\right]$$ dans **$$\theta(t)$$**

- $\Gamma$ — fonction Gamma (généralisation de la factorielle aux réels)
- $\text{Im}(\cdot)$ — partie imaginaire d'un nombre complexe

La partie imaginaire d'un logarithme de Gamma où la fonction
Γ (Gamma) est une généralisation de la factorielle :

Γ(1) = 1, Γ(2) = 1, Γ(3) = 2, Γ(4) = 6…
En gros, Γ(n) = (n−1)! pour les entiers. Mais ici, on l'évalue en un nombre complexe : ¼ + ½it.

> Capture la rotation due à la fonction Gamma

**Notations2 de :** $$\frac{t}{2}\ln\pi$$  dans **$$\theta(t)$$**

- Une correction logarithmique

> Corrige la dérive de phase liée à π. Ce terme soustrait une quantité qui grandit doucement avec t. Il compense la "dérive" naturelle de la phase quand t augmente.

---