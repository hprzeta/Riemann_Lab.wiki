# Formules de référence — Fonction zêta de Riemann

## Définitions fondamentales

### Série de Dirichlet (Re(s) > 1)
ζ(s) = Σ_{n=1}^∞ 1/n^s = 1 + 1/2^s + 1/3^s + ...

### Produit d'Euler (Re(s) > 1)
ζ(s) = Π_p (1 - p^{-s})^{-1}   [produit sur tous les premiers p]

### Prolongement analytique
ζ(s) est définie sur ℂ \ {1}, avec un pôle simple en s=1

### Équation fonctionnelle
ζ(s) = 2^s · π^{s-1} · sin(πs/2) · Γ(1-s) · ζ(1-s)

### Fonction xi (symétrique)
ξ(s) = ½ s(s-1) π^{-s/2} Γ(s/2) ζ(s)
ξ(s) = ξ(1-s)   ← symétrie clé

## Fonction Z de Hardy (calcul des zéros)

Z(t) = e^{iθ(t)} · ζ(½ + it)   ← réelle pour t réel

### Fonction θ(t)
θ(t) = Im[ln Γ(¼ + it/2)] - (t/2)·ln(π)

Propriété clé : Z(t) = 0 ⟺ ζ(½ + it) = 0
→ Détecter les zéros de Z(t) suffit pour trouver les zéros de ζ sur la droite critique

⚠️ RÈGLE CRITIQUE : utiliser Z(t) de Hardy pour la détection des changements
de signe, JAMAIS Re(ζ(½+it)). Re(ζ) introduit de faux changements de signe
dus à la rotation de phase φ(t) → c'est le bug qui a cassé v1 vers t≈432.

## Hypothèse de Riemann

Tous les zéros non triviaux de ζ(s) vérifient Re(s) = 1/2

Zéros triviaux : s = -2, -4, -6, ... (négatifs pairs)
Zéros non triviaux : dans la bande 0 < Re(s) < 1

## Formule de Riemann-von Mangoldt

N(T) = nombre de zéros avec 0 < Im(s) < T
N(T) ≈ (T/2π) · ln(T/2πe) + O(ln T)

⚠️ RÈGLE CRITIQUE : la forme EXACTE est ln(T/(2πe)), JAMAIS ln(T/2π).
La forme incorrecte sous-estimait N(100 000) de ~64% (49 346 au lieu de
138 067) → estimations de durée totalement fausses.

Forme développée :
N(T) = (T/2π)·ln(T/2πe) - T/2π + 7/8 + S(T) + ...
où S(T) = (1/π)·arg ζ(½+iT) est le terme oscillant.

⚠️ Affichage Turing : distinguer explicitement MANQUE (delta > 0) vs
SURPLUS (delta < 0).

## 10 premiers zéros (référence LMFDB)

| n  | γ_n (partie imaginaire)     |
|----|----------------------------|
| 1  | 14.134725141734693...       |
| 2  | 21.022039638771555...       |
| 3  | 25.010857580145688...       |
| 4  | 30.424876125859513...       |
| 5  | 32.935061587739189...       |
| 6  | 37.586178158825671...       |
| 7  | 40.918719012147495...       |
| 8  | 43.327073280914999...       |
| 9  | 48.005150881167159...       |
| 10 | 49.773832477672286...       |

## Formule de Riemann-Siegel (approximation rapide)

Z(t) ≈ 2 · Σ_{n=1}^{N(t)} cos(θ(t) - t·ln(n)) / √n   où N(t) = floor(√(t/2π))

⚠️ RÈGLE CRITIQUE (bug Z_batch, session v4.1) : N(t) DÉPEND DE t et change
à CHAQUE point. Une version vectorisée NAÏVE qui applique un N_max FIXE
(basé sur le t le plus grand du batch) à tous les points est FAUSSE :
les termes n > N(t) ne font pas partie de la somme et faussent le signe.
→ Résultat observé : 359 désaccords de signe vs mpmath.siegelz.

SOLUTION (Z_vect_correct) : appliquer un masque booléen par ligne
mask[k,n] = (n ≤ N(t_k)) → chaque ligne n'accumule que ses N(t_k) termes
exacts. Résultat après correction : 0 désaccord sur 4 plages testées.

### Erreur de troncature Riemann-Siegel
La somme principale tronquée à la correction C0+C1 a une erreur résiduelle :
erreur = O(t^{-3/2})   ← décroît quand t augmente

| Niveau de correction | Précision typique |
|---|---|
| RS sans correction | ~1e-1 |
| RS + C0 | ~1e-2 |
| RS + C0 + C1 | ~1e-3 |
| RS + 3-5 termes | ~1e-8 |
| mpmath.siegelz | ~1e-12 |

Conséquence pratique (v4.1) : l'écart Z_vect_correct vs mpmath.siegelz passe
de 1.4e-2 (t≈14) à 1.2e-4 (t≈9900). Pour la DÉTECTION seul le SIGNE compte,
donc cette erreur n'empêche pas de trouver les bons intervalles. L'affinage
haute précision (Illinois) corrige ensuite la position exacte du zéro.

## Pas d'échantillonnage adaptatif (scan de Z)

STEP = min( 2π / (5·ln(T/2π)) ,  0.10 )

⚠️ RÈGLE CRITIQUE : ce STEP garantit de ne pas rater de zéros quand t grandit
(les zéros se resserrent). Un pas fixe trop grand rate des zéros à grand T.

## Affinage Illinois (raffinement de la position du zéro)

Une fois un intervalle [t_a, t_b] avec changement de signe détecté, on affine
par la méthode d'Illinois (variante de la fausse position) :

t_zéro = findroot(Z, (t_a, t_b), solver="illinois", tol=1e-12)

⚠️ tol=1e-12 cohérent avec mp.dps=35. tol=1e-20 à 35 dps est IMPOSSIBLE (bug v2).
⚠️ L'affinage Illinois domine 80-90% du temps total → cible d'optimisation.

## Conjecture de Montgomery (espacements)

Les espacements normalisés Δγ_n = (γ_{n+1} - γ_n) · ln(γ_n/2π) / 2π
suivent la distribution GUE (Gaussian Unitary Ensemble) :
p(s) = (π/2) s · e^{-πs²/4}   ← corrélation avec matrices aléatoires

## Lien avec les nombres premiers

π(x) = li(x) - Σ_ρ li(x^ρ) + ...   [formule explicite de Riemann]
où la somme porte sur les zéros non triviaux ρ

La HR ⟹ |π(x) - li(x)| = O(√x · ln x)   [meilleure borne sur l'erreur]

---
*Dernière mise à jour : 31 mai 2026 — enrichi session v4.1 (STEP, N(t) variable, troncature RS, Illinois)*
