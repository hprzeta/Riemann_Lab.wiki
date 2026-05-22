---
name: phase-c-illinois
description: >
  Skill pour la Phase C du projet Riemann_Lab — portage de l'affinage Illinois
  en C avec libmpfr/libmpc pour ×5–10 sur le goulot d'étranglement actuel.
  Se déclenche sur : "Phase C", "libmpfr", "Illinois en C", "affinage C",
  "python-flint", "arb", "extension Python C", "ctypes", "cffi",
  "Odlyzko-Schönhage", "module C", "branche Riemann_Lab_C",
  "accélération Illinois", "mpfr_t", "mpfr_set_d", "mpfr_cos".
version: 0.1.0
date: 2026-05-19
---

# Phase C — Illinois en C / libmpfr

## Contexte

Le profilage de `compute_zeros_v3.py` montre que l'affinage Illinois
(méthode de la sécante modifiée, 50 dps via mpmath) représente **80–90% du
temps total**. La GPU n'accélère que la détection Z(t) (10–20%).

**Objectif de la Phase C :** porter la méthode Illinois en C avec libmpfr
pour obtenir ×5–10 supplémentaires sur l'affinage, ramenant T=100 000 à
quelques heures au lieu de 20–40h.

```
Branche GitHub : Riemann_Lab_C
Dossier local  : ~/projet_zeta/src/calculs/optimisation/c_modules/
```

## Méthode Illinois — rappel mathématique

L'Illinois est une variante de la méthode de la sécante pour trouver les
zéros de Z(t). Elle évite la stagnation de la méthode de la sécante pure :

```
Étant donné a, b tels que Z(a)·Z(b) < 0 :
  1. c = b − Z(b)·(b−a) / (Z(b)−Z(a))          ← sécante
  2. Si Z(a)·Z(c) < 0 : b=c  (réduire [a,c])
     Sinon            : a=c, Z(a) *= 0.5         ← correction Illinois
  3. Répéter jusqu'à |b−a| < tolérance (1e-12)
```

La précision 50 dps dans mpmath implique des calculs en virgule flottante
multi-précision à chaque itération. libmpfr permet la même précision en C
avec des performances ×3–5 vs mpmath (Python overhead éliminé).

## Architecture C proposée

```
c_modules/
├── illinois_mpfr.c      ← affinage Illinois avec libmpfr (mpfr_t 170 bits ≈ 50 dps)
├── illinois_mpfr.h      ← header
├── z_function.c         ← Z(t) en C (formule RS, float64 pour la détection)
├── z_function.h
├── Makefile             ← compile en .so partagé
└── test_illinois.py     ← test Python via ctypes/cffi
```

## Squelette illinois_mpfr.c

```c
#include <mpfr.h>
#include <stdio.h>
#include <math.h>

#define PREC 170  /* 170 bits ≈ 51 décimales */
#define MAX_ITER 100

/*
 * Z_mpfr : évalue Z(t) via formule Riemann-Siegel en précision MPFR
 * (version simplifiée — à compléter avec les termes de correction)
 */
void Z_mpfr(mpfr_t result, mpfr_t t) {
    mpfr_t theta, sum, term, n_val, ln_n, cos_arg;
    mpfr_inits2(PREC, theta, sum, term, n_val, ln_n, cos_arg, NULL);

    /* N = floor(sqrt(t / 2π)) */
    mpfr_t pi2, t_sur_2pi;
    mpfr_inits2(PREC, pi2, t_sur_2pi, NULL);
    mpfr_const_pi(pi2, MPFR_RNDN);
    mpfr_mul_ui(pi2, pi2, 2, MPFR_RNDN);
    mpfr_div(t_sur_2pi, t, pi2, MPFR_RNDN);
    mpfr_sqrt(t_sur_2pi, t_sur_2pi, MPFR_RNDN);
    long N = mpfr_get_si(t_sur_2pi, MPFR_RNDZ);

    /* θ(t) asymptotique */
    theta_mpfr(theta, t);

    /* Somme RS */
    mpfr_set_ui(sum, 0, MPFR_RNDN);
    for (long n = 1; n <= N; n++) {
        mpfr_set_si(n_val, n, MPFR_RNDN);
        mpfr_log(ln_n, n_val, MPFR_RNDN);      /* ln(n) */
        mpfr_mul(cos_arg, t, ln_n, MPFR_RNDN); /* t·ln(n) */
        mpfr_sub(cos_arg, theta, cos_arg, MPFR_RNDN); /* θ - t·ln(n) */
        mpfr_cos(term, cos_arg, MPFR_RNDN);    /* cos(...) */
        mpfr_sqrt(n_val, n_val, MPFR_RNDN);    /* √n */
        mpfr_div(term, term, n_val, MPFR_RNDN);/* cos(...)/√n */
        mpfr_add(sum, sum, term, MPFR_RNDN);
    }
    mpfr_mul_ui(result, sum, 2, MPFR_RNDN);    /* 2·Σ */

    mpfr_clears(theta, sum, term, n_val, ln_n, cos_arg, pi2, t_sur_2pi, NULL);
}

/*
 * illinois_mpfr : affinage d'un zéro dans [a_d, b_d] à tolérance tol
 * Retourne la partie imaginaire du zéro (double)
 */
double illinois_mpfr(double a_d, double b_d, double tol) {
    mpfr_t a, b, c, Za, Zb, Zc, fa;
    mpfr_inits2(PREC, a, b, c, Za, Zb, Zc, fa, NULL);

    mpfr_set_d(a, a_d, MPFR_RNDN);
    mpfr_set_d(b, b_d, MPFR_RNDN);
    Z_mpfr(Za, a);
    Z_mpfr(Zb, b);

    for (int i = 0; i < MAX_ITER; i++) {
        /* c = b - Zb*(b-a)/(Zb-Za) */
        mpfr_t num, den, diff;
        mpfr_inits2(PREC, num, den, diff, NULL);
        mpfr_sub(diff, b, a, MPFR_RNDN);
        mpfr_mul(num, Zb, diff, MPFR_RNDN);
        mpfr_sub(den, Zb, Za, MPFR_RNDN);
        mpfr_div(num, num, den, MPFR_RNDN);
        mpfr_sub(c, b, num, MPFR_RNDN);
        Z_mpfr(Zc, c);

        /* test convergence */
        mpfr_sub(diff, b, a, MPFR_RNDN);
        mpfr_abs(diff, diff, MPFR_RNDN);
        if (mpfr_get_d(diff, MPFR_RNDN) < tol) break;

        /* Illinois step */
        mpfr_mul(fa, Za, Zc, MPFR_RNDN);
        if (mpfr_sgn(fa) < 0) {
            mpfr_set(b, c, MPFR_RNDN);
            mpfr_set(Zb, Zc, MPFR_RNDN);
        } else {
            mpfr_set(a, c, MPFR_RNDN);
            mpfr_set(Za, Zc, MPFR_RNDN);
            mpfr_mul_d(Za, Za, 0.5, MPFR_RNDN); /* correction Illinois */
        }
        mpfr_clears(num, den, diff, NULL);
    }

    double result = mpfr_get_d(c, MPFR_RNDN);
    mpfr_clears(a, b, c, Za, Zb, Zc, fa, NULL);
    return result;
}
```

## Makefile

```makefile
CC = gcc
CFLAGS = -O3 -march=native -fPIC -Wall
LIBS = -lmpfr -lgmp -lm

all: illinois_mpfr.so

illinois_mpfr.so: illinois_mpfr.c z_function.c
	$(CC) $(CFLAGS) -shared -o $@ $^ $(LIBS)

test: test_illinois.py illinois_mpfr.so
	python3 test_illinois.py

clean:
	rm -f *.so *.o
```

## Interface Python (ctypes)

```python
# test_illinois.py
import ctypes
import os

lib = ctypes.CDLL(os.path.join(os.path.dirname(__file__), 'illinois_mpfr.so'))
lib.illinois_mpfr.restype = ctypes.c_double
lib.illinois_mpfr.argtypes = [ctypes.c_double, ctypes.c_double, ctypes.c_double]

def illinois_c(a: float, b: float, tol: float = 1e-12) -> float:
    """Affinage Illinois en C/libmpfr — ×5 vs mpmath."""
    return lib.illinois_mpfr(a, b, tol)

# Vérification : premier zéro entre t=14.0 et t=14.3
zero1 = illinois_c(14.0, 14.3, 1e-12)
print(f"Premier zéro : {zero1:.15f}")
print(f"Référence    : 14.134725141734693")
print(f"Écart        : {abs(zero1 - 14.134725141734693):.2e}")
```

## Prérequis système

```bash
sudo apt install libmpfr-dev libgmp-dev gcc build-essential
# Vérifier
mpfr-config --version
```

## Étapes de la Phase C

1. **Implémenter `illinois_mpfr.c`** avec θ(t) en libmpfr
2. **Valider** sur les 10 premiers zéros (écart < 1e-12 vs LMFDB)
3. **Benchmark** Illinois C vs Illinois mpmath (sur 100 zéros)
4. **Intégrer** dans `compute_zeros_v3.py` via ctypes (fallback mpmath si .so absent)
5. **Rapport** v3→v4 : `.md` + PDF pdflatex (même structure que v2→v3)

## Prochaine étape : python-flint / Arb

Après libmpfr : utiliser `python-flint` (bindings Python de FLINT/Arb) pour
une arithmétique certifiée (interval arithmetic) — base de la méthode
Odlyzko-Schönhage partielle.

```bash
pip install python-flint  # Arb inclus
```

```python
import flint
# Calcul certifié de Z(t) avec bornes d'erreur garanties
```

## Gains attendus

| Composant | Avant (mpmath Python) | Après (C / libmpfr) | Gain |
|---|---|---|---|
| Illinois affinage | 80–90% du temps | ~15–20% | ×5–10 |
| Détection Z(t) | BATCH_CPU 3.59 z/s | inchangé | — |
| **Total estimé** | **3.59 z/s** | **~15–20 z/s** | **×4–6** |

Projection T=100 000 : 138 067 zéros ÷ 15 z/s ≈ **2.5h** (vs 10h actuellement).

---
*Dernière mise à jour : 22 mai 2026 — 238 lignes*
