# 🔬 Déficit de zéros & résolution de grille — synthèse mathématique

> **Fichier :** Analyse-Deficit-Zeros-Grille-20260906.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-09-06

> 📌 **Note du 11/11/2026** — le chiffre « 96 manquants » est celui du journal de juin 2026. Les **97 manquants** du jeu V13 à T=5·10⁶ ont été retrouvés et fusionnés le 05/11/2026 (10 016 474 zéros, Turing complet) ; cause mesurée : 84 vraies paires supprimées par `dedupliquer(0,01)` + 13 zéros isolés (voir [[JOURNAL]] 2026-11-05 et [[analyse_problemes_v16_v17]]). Le texte ci-dessous est conservé tel quel (historique daté).

> 🎯 **Rôle.** Consigne le diagnostic **définitif** des 96 zéros manquants du run T=5M,
> établi par un test A/B expérimental + trois expertises mathématiques indépendantes
> (2 moteurs externes convergents). Contient les formules à intégrer dans
> [[Formules_zeta]], les références pour [[Bibliotheques]], et les corrections pour
> le skill math du projet. **Statut central : le déficit n'est PAS une menace pour HR.**

---

## 0. Verdict en 4 lignes

1. **ULP div/mult (v13 vs v16) : RÉFUTÉ** — écart mesuré = 0, et théorie : bruit $\sim10^{-16}$ contre seuil de détection $\sim10^{-3}$ (ratio $10^{13}$).
2. **Enjambement de paires (GUE) : NÉGLIGEABLE** — $M_1\approx0{,}08$ zéro attendu (corrige l'explication historique du JOURNAL depuis v13).
3. **Cause réelle : fragilité de la formule de Riemann-Siegel à bas $t$** (erreur sur $N$ et/ou reste $R(t)$ ), révélée par la résolution de grille.
4. **Non-menace HR** : ce sont des zéros **non détectés** (limite numérique), pas des contre-exemples ; ils sont bien sur la droite critique. Objectif 1 reste validé.

---

## 1. Le cadre : détection par changement de signe

Fonction de Hardy (réelle pour $t$ réel, mêmes zéros réels que $\zeta$ sur la droite critique) :

$Z(t) = e^{i\theta(t)} \zeta(\tfrac12 + it).$

Phase de Riemann-Siegel :

$\theta(t) = \arg\Gamma\left(\tfrac14 + \tfrac{it}{2}\right) - \tfrac{t}{2}\ln\pi \approx \tfrac{t}{2}\ln\tfrac{t}{2\pi} - \tfrac{t}{2} - \tfrac{\pi}{8} + \tfrac{1}{48t} + \cdots$

> ⚠️ Correction de notation (Kimi) : $\arg\Gamma$ est un abus léger ; la forme standard est $\text{Im}\log\Gamma(\tfrac14+\tfrac{it}{2})$.

Formule de Riemann-Siegel (terme principal) :

$Z(t) \approx 2\sum_{n=1}^{N} n^{-1/2}\cos\big(\theta(t) - t\ln n\big) + R(t), \qquad N=\left\lfloor\sqrt{t/2\pi}\right\rfloor,\quad R(t)=O(t^{-1/4}).$

Détection : sur la grille $t_k = t_0 + k h$ (pas $h=\text{STEP}$),

$Z(t_k)\cdot Z(t_{k+1}) < 0 \Rightarrow \text{un zéro dans } [t_k, t_{k+1}].$

> Cette condition détecte un nombre **impair** de zéros dans l'intervalle ; elle ne distingue pas 1 de 3, et rate une paire serrée où $Z$ ne change pas de signe entre les deux zéros.

---

## 2. Réfutation de l'hypothèse ULP (division vs multiplication)

**La différence entre binaires** (seule) :

$\textbf{v13 : } \frac{\cos(\cdot)}{\sqrt{n}}\ \text{(1 arrondi)} \qquad \textbf{v16 : } \cos(\cdot)\times \underbrace{\tfrac{1}{\sqrt n}}_{\text{précalculé}}\ \text{(2 arrondis)}.$

**Erreur différentielle par terme** ($\varepsilon = \varepsilon_{\text{mach}} \approx 2{,}22\times10^{-16}$) :

$|\Delta_n| = \big|\delta_n^{(v16)} - \delta_n^{(v13)}\big| \lesssim \varepsilon n^{-1/2}.$

**Accumulation sur la somme** (marche aléatoire, phases indépendantes mod $2\pi$) :

$\sigma_{\Delta Z} = \sqrt{\sum_{n=1}^{N}\big(\varepsilon n^{-1/2}\big)^2} = \varepsilon\sqrt{H_N} \approx \varepsilon\sqrt{\ln N + \gamma}.$

| $t$ | $N=\lfloor\sqrt{t/2\pi}\rfloor$ | $\sigma_{\Delta Z}$ |
|---|---|---|
| 14 | 1 | $2{,}2\times10^{-16}$ |
| $10^3$ | 12 | $3{,}9\times10^{-16}$ |
| $10^6$ | 398 | $5{,}7\times10^{-16}$ |
| $5\times10^6$ | 892 | $6{,}0\times10^{-16}$ |

**Seuil pour rater un zéro.** Près d'un zéro simple $\rho$, $Z(t)\approx Z'(\rho)(t-\rho)$. Au point de grille le plus défavorable :

$\lvert Z\rvert_{\text{grille,min}} \approx \lvert Z'(\rho)\rvert\cdot\frac{\text{STEP}}{2}, \qquad \lvert Z'(\rho)\rvert_{\text{typ}} \sim \frac{1}{2\pi}\ln\frac{t}{2\pi} \approx 0{,}4\ln\frac{t}{2\pi}$

(théorie de Gonek-Hughes). Numériquement, $\lvert Z\rvert_{\text{grille,min}}\sim 10^{-3}$.

**Verdict quantitatif :**

$\frac{\lvert Z\rvert_{\text{grille,min}}}{\sigma_{\Delta Z}} \approx \frac{10^{-3}}{10^{-16}} = 10^{13}.$

Le bruit ULP est **$10^{13}$ fois trop petit** pour faire basculer un signe. Prédiction : **0 zéro raté** par ce mécanisme. Observé : 96. → **Hypothèse réfutée** (par 10 ordres de grandeur), en accord avec le test A/B (écart = 0).

---

## 3. Réfutation de l'enjambement de paires (M1, statistique GUE)

Densité des zéros (Riemann-von Mangoldt, **théorème**) :

$\rho(t) = \frac{1}{2\pi}\ln\frac{t}{2\pi}, \qquad \bar\delta(t) = \frac{1}{\rho(t)} = \frac{2\pi}{\ln(t/2\pi)}.$

Sous **conjecture** de Montgomery (espacements normalisés $s=(\gamma_{j+1}-\gamma_j)/\bar\delta(t)$ suivant la statistique GUE, noyau de Gaudin) :

$p(s) \sim \frac{\pi^2}{3}s^2 \quad(s\to0), \qquad F(\alpha) = \int_0^\alpha p(s) ds \sim \frac{\pi^2}{9}\alpha^3.$

Nombre attendu de paires d'espacement $< h$ :

$M_1(h) = \int_{T_{\min}}^{T_{\max}} \rho(t) F\left(\frac{h}{\bar\delta(t)}\right) dt \sim \frac{\pi^2}{9}\int \rho(t)\left(\frac{h\ln(t/2\pi)}{2\pi}\right)^{3} dt.$

Application ($h=0{,}001571$, fenêtre $[14, 1{,}39\times10^6]$, $N\approx2{,}5\times10^6$) :

$M_1(h) \approx \frac{\pi^2}{9}\cdot\langle\alpha^3\rangle\cdot N \approx 0{,}06\text{–}0{,}08 \text{ zéro}.$

→ M1 prédit $\sim0{,}1$ zéro, pas 18-51. **Négligeable de deux ordres de grandeur.**

**De plus, M1 prédit la MAUVAISE localisation.** Avec un pas fixe,

$\alpha(t) = \frac{h}{\bar\delta(t)} = \frac{h}{2\pi}\ln\frac{t}{2\pi} \nearrow \text{ avec } t,$

donc M1 croîtrait à **haut** $t$ — l'inverse de l'observation (>90 % à bas $t$). L'enjambement est donc **doublement écarté**.

---

## 4. La cause réelle : fragilité de RS à bas *t*

Puisque le mode « tangence » (M2) **n'existe pas pour la $Z$ exacte** (théorème des valeurs intermédiaires : un zéro simple produit toujours un changement de signe), les ratés viennent de l'**erreur d'approximation** de la fonction échantillonnée $Z_{\text{RS}}$. Un zéro échappe quand :

$|R(t)| \gtrsim |Z'(\gamma)|\cdot\frac{h}{2}.$

Deux canaux, non exclusifs, tous deux concentrés à bas $t$ :

**(A) Hypothèse Kimi — erreur sur $N=\lfloor\sqrt{t/2\pi}\rfloor$ (la plus actionnable).**
Une erreur de $\pm1$ sur $N$ a un impact relatif $\sim 1/N$ sur la somme :

$t=14:\ N=1 \Rightarrow \text{impact } 100\text{–}200\text{％}, \qquad t=10^6:\ N=398 \Rightarrow \text{impact } 0{,}25\text{％}.$

Profil **exactement** celui du déficit observé (massif à bas $t$, nul à haut $t$).

**(B) Hypothèse Grok — reste $R(t)=O(t^{-1/4})$.**

| $t$ | $t^{-1/4}$ |
|---|---|
| 14 | $0{,}52$ |
| $10^6$ | $0{,}032$ |

À bas $t$, $|R|$ est comparable à $|Z|$ ; le négliger ou l'approximer grossièrement masque des changements de signe. S'atténue en $t^{-1/4}$.

> Les deux canaux sont deux visages de la **même** fragilité : à bas $t$, la somme RS a peu de termes, donc toute petite erreur (sur $N$, sur $R$, sur $\theta$) a un effet relatif énorme.

---

## 5. Corrections aux formules (rigueur — signalées par les experts)

| Énoncé initial | Statut | Correction |
|---|---|---|
| erreur $\sim \sqrt{N}\cdot\varepsilon$ | ❌ imprécis | échelle des termes = $n^{-1/2}$, pas constante → erreur RMS $= \varepsilon\sqrt{\ln N}$ (quasi-constante $\sim10^{-16}$), **pas** $\sqrt{N} \varepsilon$ |
| $\lvert Z(t)\rvert$ typique croît en $t^{1/4}$ | ⚠️ partiel | seuls les **maxima locaux** croissent en $t^{1/4}$ (conj. Farmer-Gonek-Hughes) ; la valeur **typique** est $O(\sqrt{\ln t})$ → l'argument « $\lvert Z\rvert$ petit à bas $t$ » est affaibli : c'est $N$ petit qui compte |
| M2 « tangence » sur $Z$ exacte | ❌ inexact | n'existe pas pour $Z$ exacte (TVI) ; n'apparaît que sur $Z_{\text{RS}}$ approchée |
| $\arg\Gamma$ | notation | forme standard : $\text{Im}\log\Gamma(\tfrac14+\tfrac{it}{2})$ |
| $R(t)=O(t^{-1/4})$ | ✔ | mais constante implicite $\sim0{,}1\text{–}1$ ; non négligeable à bas $t$ |

---

## 6. Test décisif à faire (5 min, aucun run long)

Discriminer canal (A) vs (B) :
```
1. Instrumenter scan_arb.c : logger N=⌊√(t/2π)⌋ et l'argument sqrt (printf %.17g)
   aux t des zéros manquants (segments 0-1).
2. Comparer N_calculé vs N_exact à ces points.  (NB : le test A/B a montré
   v13≡v16, donc chercher N_calculé vs N_EXACT, pas v13 vs v16.)
3. Si N faux de ±1 concentré à bas t → canal (A) confirmé.
   Si N exact partout → tester le reste R(t) (canal B) : recalcul haute précision
   sur un échantillon bas-t, voir si le déficit disparaît.
```

---

## 7. Solution long terme (v17) — schéma hybride

Consensus des experts. Pour un déficit $\varepsilon<1$ jusqu'à $T=5\times10^6$ à coût minimal :

- **(a) pas global plus fin** : coût $\sim N^{4/3}$, n'attaque pas la vraie cause. ✗
- **(b) pas local adaptatif** $h(t)\propto\bar\delta(t)$ : coût $\sim N/c$, mieux d'un facteur $N^{1/3}$. ~
- **(c) hybride (recommandé)** : grille grossière $h\sim\bar\delta(t)$ + raffinement local (Newton/dichotomie) sur intervalles suspects + **formule RS haute précision / multiprécision uniquement pour $t\le T_0$** ($T_0\sim10^5\text{–}10^6$). Coût quasi-linéaire $N + O(N\cdot P_{\text{suspect}})$, $P_{\text{suspect}}\sim10^{-3}\text{–}10^{-4}$. ✓

Cohérent avec l'horizon Odlyzko-Schönhage.

---

## 8. INSTRUCTIONS POUR CLAUDE CODE

> À exécuter demain. Montrer chaque diff AVANT push. Ne toucher à aucune clé/token.

1. **[[Formules_zeta]]** — ajouter une section « Déficit de détection & résolution de grille » avec : la condition de raté $\lvert R\rvert\gtrsim\lvert Z'(\gamma)\rvert h/2$, la densité $\rho(t)$ et $\bar\delta(t)$, le taux d'enjambement $M_1(h)$, le seuil $\lvert Z\rvert_{\text{grille,min}}$. Rappeler les **corrections §5** (RMS $=\varepsilon\sqrt{\ln N}$ ; $\lvert Z\rvert$ typique $\sim\sqrt{\ln t}$).

2. **[[Bibliotheques]]** — ajouter les références utilisées :
   - Riemann-von Mangoldt (densité $\rho(t)$ ) — théorème.
   - Montgomery (corrélation de paires, GUE) — **conjecture**.
   - Gaudin / noyau sinusoïdal ($p(s)\sim\tfrac{\pi^2}{3}s^2$).
   - Gonek-Hughes (moments de $Z'(\rho)$ ).
   - Farmer-Gonek-Hughes (maxima $\sim t^{1/4}$) — conjecture.
   - Turing-Backlund ($N(T)=\theta(T)/\pi+1+S(T)$ ) — comptage exact.

3. **Skill math du projet** (`riemann-lab`) — ajouter un mémo « pièges numériques RS à bas $t$ » : la fragilité vient de $N$ petit ($t=14\Rightarrow N=1$), pas de $\lvert Z\rvert$ petit ; l'ULP est toujours négligeable ($10^{-16}$ vs seuil $10^{-3}$) ; l'enjambement GUE est négligeable ($M_1\sim0{,}1$).

4. **[[JOURNAL]]** — entrée datée 06/09 : verdict (ULP réfuté, enjambement réfuté, cause = fragilité RS bas $t$, non-menace HR), et **corriger** l'ancienne explication « paires enjambées » notée depuis v13 (invalidée : $M_1\approx0{,}08$).

5. **KaTeX** (rappel projet) : échapper `_` en `\_` dans `\text{...}`, `%` en `\%` en mode math. Pages wiki à la **racine**. Resync en-tête + pied de page (date + nb lignes) de chaque fichier modifié.

6. Fournir les commandes `git push` du wiki après validation des diffs.

---

*Analyse-Deficit-Zeros-Grille-20260906.md · wiki racine · branche master · hprzeta · MAJ 2026-09-06 · 11 novembre 2026 (note sur le chiffre 96, révisé en 97) · 203 lignes*
