# Animations et visualisations interactives

> **Riemann_Lab · GitHub Pages**
> [hprzeta.github.io/Riemann_Lab](https://hprzeta.github.io/Riemann_Lab/)
> Dark theme · KaTeX · Canvas · Sliders — aucune installation requise.
> Les 8 premières ont été vérifiées Playwright le 6 juin 2026 : 0 erreur JS, 0 erreur KaTeX, canvas non-vides, sliders réactifs. Les 4 suivantes (11 juin 2026) n'ont pas été vérifiées de la même façon.

---

## Vue d'ensemble

| Animation | Concept central | Cours associé |
|-----------|----------------|--------------|
| [θ(t) de Riemann-Siegel](#animation_theta--θt-de-riemann-siegel) | θ(t), Z(t), équation fonctionnelle, Backlund | [[niveau-4-zeta]] |
| [Séries de Dirichlet](#animation_series_dirichlet--séries-de-dirichlet) | Convergence $\sum 1/n^s$, frontière $\sigma=1$ | [[niveau-1-series]] |
| [Produit eulérien](#animation_produit_eulerien--produit-eulérien) | $\prod(1-p^{-s})^{-1}$, premiers infinis | [[niveau-1-series]] |
| [Plan complexe](#animation_plan_complexe--plan-complexe) | Heatmap $\lvert\zeta(\sigma+it)\rvert$, bande critique | [[niveau-2-analyse-complexe]] |
| [Fonction Γ](#animation_gamma--fonction-gamma) | Pôles, réflexion Euler, lien $\xi$ | [[niveau-3-gamma-dirichlet]] |
| [Distribution des zéros](#animation_distribution_zeros--distribution-des-zéros) | $N(T)$ von Mangoldt, GUE vs Poisson | [[niveau-5-expert]] |
| [Zéros non triviaux](#animation_zeros_non_triviaux--zéros-non-triviaux) | Plan ℂ + $Z(t)$ + HR | [[niveau-4-zeta]] |
| [Mur de latence](#animation_mur_latence--mur-de-latence) | Goulot $O(\sqrt{t})$, performance v4.1 | [[niveau-5-expert]] |
| [Distribution des gaps — GUE vs STEP](#animation_gaps_gue--distribution-des-gaps--gue-vs-step) | Loi de Wigner (GUE), choix de STEP, zéros manquants | [[niveau-5-expert]] |
| [Illinois adaptatif — v7](#animation_illinois_adaptatif--illinois-adaptatif--v7--2-phases-de-calcul) | Affinage Illinois en 2 phases (v6 contre v7) | [[niveau-4-zeta]] |
| [Coût RS — N_termes](#animation_ntermes_rs--coût-rs--n_termes-et-bottleneck-illinois_c) | $N_{\text{termes}}$, goulot de l'affinage, vitesse en $1/\sqrt{t}$ | [[niveau-4-zeta]] |
| [Précision mpfr & limbs](#animation_prec_mpfr--précision-mpfr--limbs--le-vrai-levier-v7) | Précision binaire, limbs, SIMD | [[niveau-4-zeta]] |

---

## Détail des animations

### animation_theta — θ(t) de Riemann-Siegel

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_theta.html)**

Réécriture complète pédagogique en 5 sections :

1. Définition exacte : $\theta(t) = \arg\Gamma\left(\tfrac{1}{4}+\tfrac{it}{2}\right) - \tfrac{t}{2}\ln\pi$
2. Approximation de Stirling (valide pour $t \geq 20$) :
   $$\theta(t) \approx \frac{t}{2}\ln\frac{t}{2\pi} - \frac{t}{2} - \frac{\pi}{8} + \frac{1}{48t}$$
3. Équation fonctionnelle : $\zeta\left(\tfrac{1}{2}+it\right) = e^{-i\theta(t)}Z(t)$
4. Comptage de Backlund : $N(T) = \frac{1}{\pi}\theta(T) + 1$
5. Table des 10 premiers zéros non-triviaux

**Interactivité :** slider $t \in [14, 200]$ → 3 vues simultanées : θ(t), Z(t), plan ℂ.

---

### animation_series_dirichlet — Séries de Dirichlet

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_series_dirichlet.html)**

- Convergence partielle $\zeta(s) = \sum_{n=1}^{N} \frac{1}{n^s}$ en temps réel
- 3 régimes : $\text{Re}(s) > 1$ (convergence), $\text{Re}(s) = 1$ (frontière), $\text{Re}(s) < 1$ (divergence)
- Série $\eta$ alternée : $\eta(s) = \sum_{n=1}^{\infty} \frac{(-1)^{n-1}}{n^s}$ — prolongement vers $\text{Re}(s) > 0$

**Interactivité :** sliders $\sigma$ (partie réelle) + $N$ (nombre de termes).

---

### animation_produit_eulerien — Produit eulérien

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_produit_eulerien.html)**

- Visualisation de $\zeta(s) = \prod_{p\ \text{premier}} \frac{1}{1-p^{-s}}$ (jusqu'à $p = 97$)
- Preuve visuelle de l'infinité des nombres premiers (argument de Euler)
- Convergence du produit partiel vs valeur exacte
- Connexion à la factorisation de Hadamard

**Interactivité :** sliders $\sigma$ + nombre de premiers retenus.

---

### animation_plan_complexe — Plan complexe

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_plan_complexe.html)**

- Heatmap $|\zeta(\sigma+it)|$ calculée sur grille 80×110
- Pôle en $s=1$, bande critique $0 < \text{Re}(s) < 1$, zéros triviaux
- Localisation des premiers zéros non-triviaux sur $\text{Re}(s) = \tfrac{1}{2}$

**Interactivité :** sliders $\sigma + t$ + coupes horizontale/verticale en temps réel.

---

### animation_gamma — Fonction Gamma

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_gamma.html)**

- Courbe $\Gamma(x)$ sur $\mathbb{R}$ (calcul Lanczos)
- Pôles aux entiers négatifs $0, -1, -2, \ldots$
- Formule de réflexion d'Euler : $\Gamma(s)\Gamma(1-s) = \dfrac{\pi}{\sin(\pi s)}$
- Propriété sur la droite critique : $\left|\Gamma\left(\tfrac{1}{2}+it\right)\right| = \sqrt{\dfrac{\pi}{\cosh(\pi t)}}$ — lien avec $\xi(s)$

**Interactivité :** sliders $x$ (réel) + $t$ (droite critique).

---

### animation_distribution_zeros — Distribution des zéros

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_distribution_zeros.html)**

- Comptage $N(T)$ vs formule de von Mangoldt :
  $$N(T) \approx \frac{T}{2\pi}\ln\frac{T}{2\pi e} + \frac{7}{8}$$
- Espacements normalisés $\delta_n = (t_{n+1}-t_n)\frac{\ln t_n}{2\pi}$
- Comparaison GUE (conjecture de Montgomery) vs distribution de Poisson
- Table des 20 premiers espacements normalisés

**Interactivité :** slider $T \in [14, 100]$ avec mise à jour dynamique.

---

### animation_zeros_non_triviaux — Zéros non triviaux

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_zeros_non_triviaux.html)**

- Visualisation dans le plan ℂ : trajectoire de $\zeta\left(\tfrac{1}{2}+it\right)$
- Courbe $Z(t)$ de Hardy avec changements de signe → zéros sur la droite critique
- Connexion visuelle avec l'hypothèse de Riemann : tous les zéros sur $\text{Re}(s) = \tfrac{1}{2}$

**Interactivité :** sliders sur $\sigma$ et $t$.

---

### animation_mur_latence — Mur de latence

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_mur_latence.html)**

- Visualisation du goulot $O(\sqrt{t})$ : $N_{RS} = \lfloor\sqrt{t/2\pi}\rfloor$ termes de la formule de Riemann-Siegel
- Coût par appel Illinois-C selon $t$ : ~59 ms à $t=400$, ~159 ms à $t=9 000$
- Performance v4.1 : **18.65 z/s** à $T = 10 000$ (4 workers, Phase C Option B)

**Interactivité :** interactif.

---

### animation_gaps_gue — Distribution des gaps — GUE vs STEP

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_gaps_gue.html)**

- Espacement moyen $\delta(t) = \dfrac{2\pi}{\ln(t/2\pi)}$ (densité locale de von Mangoldt)
- Loi de Wigner (GUE) des gaps normalisés : $p_{\text{GUE}}(s) = \dfrac{\pi}{2} s e^{-\pi s^2/4}$ et fraction de gaps inférieurs à un seuil
- Tableau STEP contre zéros manquants à $T = 100000$ : STEP = 0.100 → 17 manquants, 0.050 → 5, 0.022 ($\delta/3$) → 2072 et sur-échantillonnage massif, 0.010 → 0
- Règle de sécurité : $\text{STEP} \leq g_{\min}/2 \approx 0.010$, avec $g_{\min} \approx 0.019$ (10 000 premiers zéros)

**Interactivité :** sliders $t$ et STEP, 2 graphiques (δ(t) ; histogramme GUE et STEP).
*Page du 11 juin 2026 (état v6 : STEP fixe 0.010) ; le STEP actuel est adaptatif, voir [[Formules_zeta]].*

---

### animation_illinois_adaptatif — Illinois adaptatif — v7 : 2 phases de calcul

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_illinois_adaptatif.html)**

- Coût d'un zéro en v6 (10 itérations Illinois à $N(t) = \lfloor\sqrt{t/2\pi}\rfloor$ termes) contre v7 en deux phases
- Phase 1 (itérations 1 à 8) : $N_{\text{fast}} = \max(5, \lfloor N(t)/4 \rfloor)$ termes, 64 bits, tolérance $10^{-4}$ ; phase 2 (itérations 9 et 10) : $N_{\text{full}}$ termes, 116 bits, tolérance $10^{-12}$
- À $t = 77000$ : 1230 ms par zéro en v6 contre ~264 ms estimés en v7 (gain ×4.7)
- Durée estimée à $T = 100000$ sur 4 workers : ~130 min (v6) contre ~28 min (v7), avant le run réel

**Interactivité :** slider $t$, 2 graphiques (itérations par phase ; répartition du temps CPU).
*Page du 11 juin 2026 : chiffres v7 estimés avant mesure ; voir [[Etape-1-Calcul-des-zeros-non-triviaux]].*

---

### animation_ntermes_rs — Coût RS — N_termes et bottleneck illinois_C

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_ntermes_rs.html)**

- Nombre de termes de Riemann-Siegel $N_{\text{termes}}(t) = \lfloor\sqrt{t/2\pi}\rfloor$, coût par appel en $O(\sqrt{t})$
- Vitesse mesurée en v6 : $v(t) \approx C/\sqrt{t}$ avec $C \approx 1700$ (points $t$ = 1 000, 10 000, 77 000)
- Répartition du temps CPU à $T = 100000$ (v6) : l'affinage Illinois est le goulot principal (83 %)
- Simulation du levier « $N_{\max}$ » : à $T = 100000$, $N_{\text{termes}} = 126$, donc $N_{\max} = 111$ donnerait ×1.14

**Interactivité :** sliders $t$, $t$ (vitesse) et $N_{\max}$, 4 graphiques.
*Page du 11 juin 2026 (données v6).*

---

### animation_prec_mpfr — Précision mpfr & limbs — le vrai levier v7

**[▶ Ouvrir l'animation](https://hprzeta.github.io/Riemann_Lab/animation_prec_mpfr.html)**

- $N_{\text{limbs}} = \lceil \text{prec}/64 \rceil$ et coût par appel $t_{\text{appel}} \approx 1.47 \times N_{\text{limbs}}^2$ ms : à 64 bits (1 limb), libmpfr utilise des routines SIMD (AVX2)
- Récapitulatif mesuré de la v7 : 23.5 → 1.47 ms par appel à $T = 5000$ (×16), durée à $T = 100000$ de ~113 à 30.9 min (×3.7), Turing-Backlund COMPLET
- Leçon : la théorie prédisait ×4.6 par réduction de $N_{\text{termes}}$, la mesure donne ×16 par la précision binaire : mesurer avant de choisir le levier
- Perspectives v8 : W=8 workers, précision de phase 2 à 80 bits

**Interactivité :** sliders de précision (bits) et de précision rapide.
*Commit 8637098, page du 11 juin 2026.*

---

## Vérification technique

| Critère | Résultat |
|---------|---------|
| Erreurs JavaScript | 0 sur les 8 premières animations ✅ (les 4 de juin : contrôle à faire) |
| Erreurs KaTeX | 0 sur les 8 premières animations ✅ (les 4 de juin : contrôle à faire) |
| Canvas non-vides | ✅ |
| Sliders réactifs | ✅ |
| Navigateur | Chromium headless (Playwright, 6 juin 2026) |

---

## Intégration dans le cours

Ces animations sont référencées dans chaque page de cours au niveau concerné :

| Page | Animations intégrées |
|------|---------------------|
| [[niveau-1-series]] | animation_series_dirichlet · animation_produit_eulerien |
| [[niveau-2-analyse-complexe]] | animation_plan_complexe |
| [[niveau-3-gamma-dirichlet]] | animation_gamma · animation_produit_eulerien |
| [[niveau-4-zeta]] | animation_theta · animation_zeros_non_triviaux · animation_distribution_zeros |
| [[niveau-5-expert]] | animation_distribution_zeros · animation_mur_latence |

---
*Animations.md · wiki racine · branche master · hprzeta · MAJ 12 novembre 2026 (7 ancres du tableau corrigées) · 11 novembre 2026 (4 animations ajoutées ; cours associé de prec_mpfr) · 6 juin 2026 : version initiale · 12 novembre 2026 (titres sans symbole, ancres du tableau mises à jour : D27) · 217 lignes*
