## Théorie rapide

### La fonction zêta de Riemann

$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s}$$

> Définie pour $\text{Re}(s) > 1$, puis étendue par prolongement analytique.

---

### Zéros non triviaux

Les zéros non triviaux de $\zeta$ se situent dans la **bande critique** :

$$0 < \text{Re}(s) < 1$$

**Hypothèse de Riemann :** tous ces zéros vérifient $\text{Re}(s) = \tfrac{1}{2}$ — c'est la *droite critique*.

---

### Fonction Z de Hardy

##å Fonction Z de Hardy (aussi appelée fonction Z de Riemann)

### Définition

$$Z(t) = e^{i\theta(t)} \cdot \zeta\!\left(\tfrac{1}{2} + it\right)$$ \in \mathbb{R}$$

### Propriétés fondamentales

| Propriété | Énoncé |
|-----------|--------|
| Réalité | $Z(t) \in \mathbb{R}$ pour tout $t \in \mathbb{R}$ |
| Zéros | $Z(t) = 0 \iff \zeta\!\left(\tfrac{1}{2}+it\right) = 0$ |

Grâce à la propriété de réalité, on peut détecter les zéros par **changement de signe** : si $Z(a) > 0$ et $Z(b) < 0$, le **Théorème des Valeurs Intermédiaires (TVI)** garantit l'existence d'un zéro dans l'intervalle $]a, b[$.


- $Z(t)$ est **réelle**, ce qui permet de chercher ses **changements de signe**.
- Chaque changement de signe $\leftrightarrow$ un zéro de $\zeta$ sur la droite critique.

---

 
### Fonction thêta $\theta(t)$ de Riemann

**Définition :**

$$\theta(t) = \text{Im}\!\left[\ln \Gamma\!\left(\tfrac{1}{4} + \tfrac{it}{2}\right)\right] - \frac{t}{2}\ln(\pi)$$

**Rôle :** c'est la « phase » de $\zeta\!\left(\tfrac{1}{2} + it\right)$.

En multipliant $\zeta$ par $e^{i\theta}$, on annule la partie imaginaire et on obtient une fonction **réelle** $Z(t)$.

---

**Notations :**

- $\Gamma$ — fonction Gamma (généralisation de la factorielle aux réels)
- $\text{Im}(\cdot)$ — partie imaginaire d'un nombre complexe

$$\theta(t) = \text{Im}\!\left[\ln \Gamma\!\left(\tfrac{1}{4} + \frac{it}{2}\right)\right] - \frac{t}{2}\ln\pi$$