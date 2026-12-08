[Sommaire](Formation-Zeta-HR) · [Chapitre 2 →](Formation-Zeta-HR-Ch02)

# Chapitre 1 — Série de Dirichlet & convergence de ζ(s)

*Sources fusionnées : Grok (Bloc 1-2), Kimi (Screenshot 1, deux onglets), DeepSeek (Capture 1, 2ᵉ série), Perplexity (Écran 1). Fil conducteur : chaque brique prépare le prolongement analytique (chapitres 6 et 11) et l'équation fonctionnelle.*

## Formule clé

$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s}, \qquad s = \sigma + it \in \mathbb{C}, \quad \sigma = \mathrm{Re}(s),\ t = \mathrm{Im}(s)$$

---

### 🟢 Niveau Débutant — Lycée

On additionne une infinité de fractions :

$$1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{4^s} + \cdots$$

Le nombre $s$ est « complexe » : on l'écrit $s = \sigma + it$, où $\sigma$ (sigma) est sa **partie réelle** et $t$ sa **partie imaginaire**. Pour l'instant, retenez seulement ceci : $\sigma$ contrôle *la vitesse à laquelle les termes rapetissent*, et $t$ contrôle *une rotation* dont on comprendra le mécanisme complet aux chapitres 3 à 5.

**Intuition centrale.** Une somme infinie ne donne un nombre fini que si ses termes rapetissent assez vite. Analogie : verser de l'eau dans des verres de plus en plus petits. Si les verres rétrécissent assez vite, le total d'eau reste fini même avec une infinité de verres. Plus $\sigma$ est grand, plus $1/n^\sigma$ décroît vite, plus la somme a de chances de converger.

**Exemple numérique simple.** Pour $s=2$ (réel, $t=0$) :

$$\zeta(2) = 1 + \frac14 + \frac19 + \frac{1}{16} + \cdots = \frac{\pi^2}{6} \approx 1{,}644934 \qquad \text{(Euler, 1735)}$$

Pour $s=1$ : $\zeta(1) = 1+\frac12+\frac13+\frac14+\cdots$ **diverge** (très lentement — c'est la série harmonique).

---

### 🔵 Niveau Intermédiaire — L1/L2

**Décomposition du terme général.** Par définition de la puissance complexe ($a^b = e^{b\ln a}$) :

$$n^s = n^{\sigma+it} = e^{(\sigma+it)\ln n} = e^{\sigma\ln n}\cdot e^{it\ln n} = n^\sigma\cdot e^{it\ln n}$$

d'où

$$\frac{1}{n^s} = n^{-s} = n^{-\sigma}\cdot e^{-it\ln n}$$

Le terme se sépare donc en deux facteurs de nature très différente :

| Facteur | Nature | Rôle |
|---|---|---|
| $n^{-\sigma}$ | réel positif | la **taille** (module) du terme |
| $e^{-it\ln n}$ | complexe, module 1 | une pure **rotation** (angle $-t\ln n$) |

Pourquoi $e^{-it\ln n}$ ne change-t-il jamais la taille ? Parce que pour tout réel $\theta$, $|e^{i\theta}|=1$ — c'est la formule d'Euler, démontrée en détail aux chapitres 4 et 5. Ici, admettons le résultat : $|\cos\theta+i\sin\theta| = \sqrt{\cos^2\theta+\sin^2\theta} = 1$.

**Conséquence immédiate :**

```math
\left|\frac{1}{n^s}\right| = n^{-\sigma}\cdot\underbrace{|e^{-it\ln n}|}_{=\,1} = n^{-\sigma}
```

Le module du terme **ne dépend que de $\sigma$**, jamais de $t$. La partie imaginaire fait tourner le terme dans le plan complexe, mais ne change pas sa longueur.

**Exemple numérique détaillé.** Prenons $n=2$, $s=2+3i$ (donc $\sigma=2$, $t=3$) :

```math
2^{-2} = 0{,}25, \qquad \ln 2 \approx 0{,}693147, \qquad -it\ln n = -i\cdot 3\cdot 0{,}693147 \approx -2{,}07944\,i
```

```math
e^{-2{,}07944\,i} = \cos(-2{,}07944) + i\sin(-2{,}07944) \approx -0{,}487 - 0{,}873\,i
```

Terme complet :

```math
\frac{1}{2^{2+3i}} \approx 0{,}25\times(-0{,}487-0{,}8734i) \approx -0{,}1217 - 0{,}2184\,i
```

*(valeur vérifiée par calcul direct en précision arbitraire : $`-0{,}12175 - 0{,}21835\,i`$, cohérente avec le calcul pas à pas ci-dessus.)*

Son module vaut **exactement** $0{,}25 = 2^{-2}$ — conforme à la formule, indépendamment de $t=3$.

---

### 🟠 Niveau Expert — L3/M1/ingénieur

**Convergence absolue.** Une série $\sum a_n$ (complexe) converge absolument si $\sum|a_n|$ converge. Ici :

$$\sum_{n=1}^{\infty}\left|\frac{1}{n^s}\right| = \sum_{n=1}^{\infty} n^{-\sigma}$$

C'est la **série de Riemann** d'exposant $\sigma$. Le chapitre 2 démontre rigoureusement (critère de comparaison série/intégrale) que :

$$\sum_{n=1}^{\infty} n^{-\sigma} < +\infty \iff \sigma > 1$$

**Convergence normale sur les demi-plans fermés.** Sur tout demi-plan $\sigma \ge 1+\delta$ ($\delta>0$ fixé), on a la majoration **indépendante de $t$** :

$$\left|\frac{1}{n^s}\right| = n^{-\sigma} \le n^{-(1+\delta)}$$

Comme $\sum n^{-(1+\delta)}$ converge, le critère de Weierstrass donne la convergence **normale**, donc **uniforme**, de la série sur ce demi-plan. Une limite uniforme locale de fonctions holomorphes étant holomorphe, $\zeta(s)$ est **holomorphe** sur tout l'ouvert $`\{\mathrm{Re}(s)>1\}`$.

**Théorie générale des séries de Dirichlet.** Pour une série $\sum a_n n^{-s}$ quelconque, il existe une **abscisse de convergence simple** $\sigma_c$ et une **abscisse de convergence absolue** $\sigma_a$, avec la relation générale :

$$0 \le \sigma_a - \sigma_c \le 1$$

Pour $\zeta(s)$ ($a_n=1$ pour tout $n$), on a $\sigma_c = \sigma_a = 1$ : il n'existe aucune bande de convergence conditionnelle pour la série $\sum n^{-s}$ elle-même — dès que $\sigma\le 1$, elle diverge purement et simplement (les termes ne tendent même pas vers 0 en module dès que $\sigma\le 0$).

---

### 🔴 Niveau Très Expert / Chercheur — M2/doctorat

**Unicité du prolongement (théorème d'identité).** La série ne définit $\zeta(s)$ que sur $`\{\mathrm{Re}(s)>1\}`$. Si une fonction holomorphe $f$ coïncide avec $\zeta$ sur un ouvert non vide, alors, par le théorème d'identité des fonctions analytiques, tout prolongement holomorphe de $\zeta$ à un domaine plus grand est **unique**. C'est ce qui légitime, aux chapitres 6 et 11, de continuer à appeler « $\zeta(s)$ » la fonction prolongée : il ne peut logiquement en exister qu'une seule.

**Non-bornitude dans la bande critique (théorème de Bohr–Landau, 1910).** Une fois le prolongement effectué (chapitres 6, 11), on démontre que $\zeta(s)$ n'est **pas bornée** dans toute bande verticale $\tfrac12<\sigma<1$ lorsque $|t|\to\infty$. Cela interdit toute convergence uniforme de la série de Dirichlet dans cette bande — même reformulée — et confirme qu'aucune « astuce » de sommation directe ne peut remplacer un véritable prolongement analytique.

**Limite structurelle à retenir.** La série $\sum n^{-s}$ est un objet **local** : elle ne « voit » que $\mathrm{Re}(s)>1$. Toute la richesse de la théorie (zéros, équation fonctionnelle, hypothèse de Riemann) vit dans une région où cette série n'a, au sens propre, *aucune existence*. C'est le fil conducteur de tout le cours.

---

> **📐 Exemple numérique**
>
> *Rappel condensé (calcul détaillé ci-dessus, niveau Intermédiaire) :* $n=2$, $s=2+3i$ → terme $\approx -0{,}1217-0{,}2184i$, de module exactement $0{,}25=2^{-2}$.
>
> *Second exemple — plus proche du LAB.* Prenons $n=3$ et $s=\tfrac12+it$ avec $t\approx14{,}134725$, l'ordonnée du **premier zéro non trivial** de $\zeta$ (valeur LMFDB, réutilisée aux chapitres 6 et 14). Ici $\sigma=1/2$, donc :
> $$\left|\frac{1}{3^{s}}\right| = 3^{-1/2} = \frac{1}{\sqrt3} \approx 0{,}57735$$
> indépendamment de $t$. Calcul complet (recalculé pour ce cours, dps=20) : $\theta = t\ln3\approx15{,}5286$ rad (soit $\approx2{,}9622$ rad modulo $2\pi$), d'où $`1/3^{s} \approx -0{,}56809 - 0{,}10301\,i`$ — module bien égal à $0{,}57735=3^{-1/2}$.
>
> Valeur de référence : $\zeta(2)=\pi^2/6\approx1{,}644934$ (Euler, 1735) ; $\zeta(1)$ diverge (série harmonique).

> **⚠️ Piège / limite**
>
> 1. **Ne pas confondre $\sigma$ et $t$.** Seule la partie réelle $\sigma$ pilote la taille (module) du terme ; $t$ ne fait que le faire tourner.
> 2. **La série ne définit $\zeta(s)$ que pour $\mathrm{Re}(s)>1$.** Écrire « $\zeta(s)=\sum n^{-s}$ » pour un $s$ quelconque est incorrect sans précision — ailleurs, $\zeta$ est définie par prolongement analytique (chapitres 6 et 11), pas par cette somme.
> 3. **Piège de nomenclature.** Plusieurs extractions sources (Grok, Kimi) nomment le critère de convergence de $\sum n^{-\sigma}$ « critère de Riemann-Bertrand ». C'est un abus de langage à corriger : le **critère de Riemann** concerne $\sum 1/n^\alpha$ (convergence ssi $\alpha>1$) ; le **critère de Bertrand** est un raffinement *distinct*, pour les séries $\sum 1/(n^\alpha(\ln n)^\beta)$, utile seulement au cas frontière $\alpha=1$. Ce cours emploie les noms corrects.

> **🔗 Lien avec le LAB**
>
> Le pipeline `compute_zeros_*` évalue les zéros de $\zeta$ **sur la droite critique $\sigma=1/2$** — une zone où la série de Dirichlet diverge purement et simplement (elle ne converge même pas conditionnellement, cf. niveau Expert ci-dessus). Toute évaluation numérique du LAB repose donc *entièrement* sur le prolongement analytique : fonction $\eta$ (chapitre 6), équation fonctionnelle et fonction $\xi$ (chapitre 11-12), ou formule de Riemann-Siegel/fonction $Z(t)$ de Hardy (chapitres 5, 10) — **jamais** sur la somme brute $\sum n^{-s}$, qui n'a ici aucun sens mathématique.

---

## Schéma — Domaine de convergence absolue de la série de Dirichlet

![Domaine de convergence absolue de ζ(s) : σ>1 en vert, bande σ≤1 nécessitant un prolongement](https://raw.githubusercontent.com/hprzeta/Riemann_Lab/Riemann_Lab_IA/cours/figures/ch01_domaine_convergence.png)

*Source éditable : [figures/ch01_domaine_convergence.svg](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/cours/figures/ch01_domaine_convergence.svg). Lecture du schéma : la série de Dirichlet définissant $`\zeta(s)`$ ne « vit » que dans le demi-plan vert $`\sigma>1`$. Tout le reste du plan complexe — y compris la droite critique $`\sigma=1/2`$ où se concentre l'intérêt du LAB — est hors de portée de cette série et nécessite un prolongement analytique (chapitres 6 et 11).*

---

[Sommaire](Formation-Zeta-HR) · [Chapitre 2 →](Formation-Zeta-HR-Ch02)

---

*Mis à jour le 14 novembre 2026 — hprzeta — [github.com/hprzeta/Riemann_Lab](https://github.com/hprzeta/Riemann_Lab)*

**Nombre de lignes du fichier : 150** — mis à jour le 8 décembre 2026 (formules protégées pour le rendu GitHub)
