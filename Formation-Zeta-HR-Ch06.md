[← Chapitre 5](Formation-Zeta-HR-Ch05) · [Sommaire](Formation-Zeta-HR) · [Chapitre 7 →](Formation-Zeta-HR-Ch07)

# Chapitre 6 — Fonction êta de Dirichlet & prolongement (bande 0<σ≤1)

*Sources fusionnées : DeepSeek (Msg6 §prolongement), Grok (Bloc 9), Kimi (Screenshot 5). Fil conducteur : première étape concrète du prolongement analytique.*

## Formule clé

```math
\eta(s) = \sum_{n=1}^{\infty}\frac{(-1)^{n-1}}{n^s} = (1-2^{1-s})\,\zeta(s)
```

**Statut : théorème prouvé.**

---

### 🟢 Niveau Débutant — Lycée

$\eta$ est la version « alternée » de $\zeta$ : $1-\tfrac1{2^s}+\tfrac1{3^s}-\tfrac1{4^s}+\cdots$. Les signes qui alternent aident les termes à se compenser : $\eta$ converge sur un domaine plus large que $\zeta$.

---

### 🔵 Niveau Intermédiaire — L1/L2

**Démonstration.** On isole les termes pairs de $\zeta(s)=\sum n^{-s}$ :

$$\sum_{n\text{ pair}} n^{-s} = \sum_{k=1}^\infty (2k)^{-s} = 2^{-s}\zeta(s)$$

Donc $2\cdot2^{-s}\zeta(s) = 2^{1-s}\zeta(s)$, et en soustrayant deux fois les pairs de $\zeta(s)$ (ce qui change leur signe et laisse les impairs intacts) :

$$\zeta(s) - 2^{1-s}\zeta(s) = (1-2^{1-s})\zeta(s) = 1-\frac1{2^s}+\frac1{3^s}-\frac1{4^s}+\cdots = \eta(s)$$

Par le critère des séries alternées (Leibniz), $\eta(s)$ converge dès que $n^{-\sigma}\to0$ en décroissant, c'est-à-dire pour $\sigma>0$ — un domaine strictement plus grand que $\sigma>1$.

---

### 🟠 Niveau Expert — L3/M1/ingénieur

**Premier prolongement.** Pour $\sigma>0$ et $s\ne1$ (où $1-2^{1-s}=0$) :

$$\zeta(s) = \frac{\eta(s)}{1-2^{1-s}}$$

**Exemple numérique (recalculé, mpmath dps=20).** $\eta(1)=\ln2\approx0{,}693147$ (série harmonique alternée, vérifié par sommation directe). $\zeta(0)=-\tfrac12$ (recalculé directement par `mpmath.zeta(0)`, en cohérence avec $\eta(0)=\tfrac12$ obtenu par sommation d'Abel et $\zeta(0)=\eta(0)/(1-2^1)=\tfrac{1/2}{-1}=-\tfrac12$).

---

### 🔴 Niveau Très Expert / Chercheur — M2/doctorat

**Piège des zéros parasites — vérifié numériquement.** Le dénominateur $1-2^{1-s}$ s'annule non seulement en $s=1$ mais aussi en $s_k=1+\dfrac{2\pi i k}{\ln2}$ ($k\in\mathbb{Z}^*$). Sont-ce des zéros de $\zeta$ ? **Non** — vérification complète (dps=20, $k=1$) :

| Quantité | Valeur recalculée |
|---|---|
| $s_1 = 1+2\pi i/\ln2$ | $`1{,}0 + 9{,}064720\,i`$ |
| $1-2^{1-s_1}$ | $\approx0$ (nul, comme attendu) |
| $\eta(s_1)$ | $\approx0$ (nul **aussi** — forme $0/0$ indéterminée) |
| $\zeta(s_1)$ (calcul direct) | $`1{,}346584 + 0{,}109876\,i`$ — **non nul** |

$\eta$ s'annule exactement là où le dénominateur s'annule, donnant une forme indéterminée $0/0$ dont la limite (calculée directement par prolongement de $\zeta$) est **non nulle**. Ces points ne sont donc *pas* des zéros de $\zeta(s)$ — piège classique des tentatives naïves de manipulation de l'équation.

---

> **📐 Exemple numérique**
>
> $\eta(1)=\ln2\approx0{,}693147$. $\zeta(0)=-0{,}5$ (vérifié directement). Zéro parasite $s_1=1+2\pi i/\ln2$ : dénominateur et $\eta(s_1)$ tous deux $\approx0$, mais $\zeta(s_1)\approx1{,}3466+0{,}1099i\ne0$ (calcul direct, dps=20).

> **⚠️ Piège / limite**
>
> Les zéros de $(1-2^{1-s})$ **ne sont pas** des zéros de $\zeta(s)$ : $\eta$ s'y annule aussi, donnant une forme $0/0$ dont la limite est non nulle (démontré numériquement ci-dessus). $\eta$ ne prolonge $\zeta$ que jusqu'à $\sigma>0$ — pour $\sigma\le0$, il faut l'équation fonctionnelle (Chapitre 11).

> **🔗 Lien avec le LAB**
>
> $\eta(s)$ offre une évaluation alternative de $\zeta$ dans la bande $0<\sigma\le1$, utile en secours quand la précision de l'équation fonctionnelle complète n'est pas nécessaire — brique intermédiaire avant le passage à Riemann-Siegel (Chapitre 10).

## Schéma — Cascade du prolongement

![Trois bandes du plan complexe : série de Dirichlet, fonction êta, équation fonctionnelle](https://raw.githubusercontent.com/hprzeta/Riemann_Lab/Riemann_Lab_IA/cours/figures/ch06_cascade_prolongement.png)

*Source éditable : [figures/ch06_cascade_prolongement.svg](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/cours/figures/ch06_cascade_prolongement.svg).*

---

[← Chapitre 5](Formation-Zeta-HR-Ch05) · [Sommaire](Formation-Zeta-HR) · [Chapitre 7 →](Formation-Zeta-HR-Ch07)

---

*Mis à jour le 12 novembre 2026 — hprzeta — [github.com/hprzeta/Riemann_Lab](https://github.com/hprzeta/Riemann_Lab)*

**Nombre de lignes du fichier : 88** — mis à jour le 8 décembre 2026 (formules protégées pour le rendu GitHub)
