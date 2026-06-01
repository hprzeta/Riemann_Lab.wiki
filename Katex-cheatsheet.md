# KaTeX Cheatsheet — Riemann Lab
> Auteur : hprzeta · Mise à jour : 1ᵉʳ juin 2026

Référence des commandes KaTeX validées pour le projet Riemann_Lab.
Moteur : KaTeX (GitHub Wiki + auto-render dans index.html).

## ❌ Interdits (bloqués par KaTeX GitHub)

| Interdit | Remplacer par |
|---|---|
| `\operatorname{Re}` | `\text{Re}` |
| `\operatorname{Im}` | `\text{Im}` |
| `\operatorname{Res}` | `\text{Res}` |
| `\operatorname{Li}` | `\text{Li}` |
| `\operatorname{arg}` | `\arg` (disponible nativement) |

## ✅ Fonctions natives KaTeX (pas besoin de \text)

```
\sin  \cos  \tan  \log  \ln  \exp
\sup  \inf  \lim  \max  \min
\arg  \det  \ker  \dim  \deg
\gcd  \Pr
```

## Alphabet grec courant dans le projet

```latex
\zeta      % ζ
\rho       % ρ  (zéros non-triviaux)
\sigma     % σ  (partie réelle de s)
\theta     % θ  (fonction de Riemann-Siegel)
\pi        % π
\Xi        % Ξ  (fonction Xi)
\Gamma     % Γ  (fonction Gamma)
\Lambda    % Λ  (fonction Lambda de von Mangoldt)
\chi       % χ  (caractère de Dirichlet)
\epsilon   % ε
\delta     % δ
\infty     % ∞
```

## Structures mathématiques fréquentes

### Série de Dirichlet
```latex
\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s}
```

### Produit eulérien
```latex
\zeta(s) = \prod_{p \text{ premier}} \left(1 - p^{-s}\right)^{-1}
```

### Droite critique
```latex
s = \tfrac{1}{2} + it, \quad t \in \mathbb{R}
```

### Partie réelle / imaginaire
```latex
\text{Re}(s) = \sigma, \quad \text{Im}(s) = t
```

### Zéros non-triviaux
```latex
\rho_n = \tfrac{1}{2} + i\gamma_n
```

### Équation fonctionnelle (forme Xi)
```latex
\xi(s) = \tfrac{1}{2}\,s(s-1)\,\pi^{-s/2}\,\Gamma\!\left(\tfrac{s}{2}\right)\zeta(s)
```

### Factorisation sur la droite critique
```latex
\zeta\!\left(\tfrac{1}{2}+it\right) = e^{-i\theta(t)}\,Z(t)
```

### Formule de Riemann-Siegel pour θ
```latex
\theta(t) = \text{Im}\!\left(\ln\Gamma\!\left(\tfrac{1}{4}+\tfrac{it}{2}\right)\right) - \frac{t}{2}\ln\pi
```

### Formule de comptage des zéros (N(T))
```latex
N(T) = \frac{T}{2\pi}\ln\frac{T}{2\pi} - \frac{T}{2\pi} + \frac{7}{8} + O\!\left(\frac{1}{T}\right)
```

## Environnements display recommandés

```latex
$$
\text{formule centrée}
$$
```

```latex
\begin{align}
  \zeta(s) &= \sum_{n=1}^{\infty} \frac{1}{n^s} \\
           &= \prod_{p} \frac{1}{1-p^{-s}}
\end{align}
```

## Ensembles courants

```latex
\mathbb{R}   % réels
\mathbb{C}   % complexes
\mathbb{Z}   % entiers
\mathbb{N}   % naturels
\mathbb{P}   % premiers (convention du projet)
```

---
*Auteur : hprzeta · Dernière mise à jour : 1ᵉʳ juin 2026 — ~116 lignes*
