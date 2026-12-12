> **Fichier :** Roadmap.md · **Dossier :** wiki racine
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-11-11

# 🗺️ Roadmap — Riemann Lab

Feuille de route globale du projet : où on en est, où on va,
et **pourquoi chaque version compte**.

---

## Vue d'ensemble — 2 objectifs

```
Objectif 1 ──────────────────────────────────────────► Objectif 2
Calcul industriel des zéros                          Agent autonome
T=100k validé ✅ · V17 en prod. (11/11/2026)         IA locale + publication
T=100k en 1,84 min ✅ (cible < 5 min atteinte)       automatique (RAG en cours)
```

---

## Objectif 1 — Calcul des zéros non-triviaux

### Pourquoi T=1 000 000 ?

Les 138 069 premiers zéros (T=100k) sont déjà dans LMFDB — pas original.
À T=1M → **~1 500 000 zéros** sur hardware modeste = contribution réelle.
C'est aussi la démonstration que le pipeline est **industriellement fiable**
avant de le confier à un agent autonome.

### Condition de passage à l'Objectif 2

**T=100k en < 5 minutes**, 0 zéro manquant, Turing-Backlund automatisé.

Pourquoi < 5 min ? L'agent autonome (Objectif 2) doit pouvoir lancer
des segments de calcul sans attendre des heures entre chaque résultat.

### Le mur de coût

Le coût croît en $O(T \cdot \sqrt{T})$ — la formule de Riemann-Siegel
nécessite $N(t) \approx \sqrt{t/2\pi}$ termes par évaluation $Z(t)$ :

$$T_{\text{total}} \approx \frac{N(T) \cdot \bar{n}_{\text{iter}} \cdot t_{\text{eval}}(T)}{W}$$

| T | Zéros | v9 (26.6 min/100k) | Cible v12 (< 5 min) |
|---|---|---|---|
| 100 000 | 138 069 | 26.6 min ✅ | < 5 min |
| 500 000 | ~760 000 | ~2.5h | ~25 min |
| **1 000 000** | **~1 500 000** | **~8h** | **~50 min** |

---

## Progression des versions — v1 → v∞

### Versions validées

| Ver. | Temps T=100k | Gain v1→vN | Algo clé | Date |
|---|---|---|---|---|
| v1 | 21h | ×1 | Newton scalar séquentiel | 2026-04 |
| v2 | 2h | ×10 | Illinois + Z(t) brackets | 2026-04 |
| v3 | 45min (T=10k) | ×28 | W=4 parallèle post-fork | 2026-05 |
| v4.1 | 9min (T=10k) | ×140 | Illinois C/libmpfr (fa,fb) | 2026-05 |
| v5 | ~1min (T=10k) | ×1 260 | `arb_fpwrap_cdouble_hardy_z` ×27 | 2026-05 |
| v6 | ~130min | — | `scan_arb.c` Z_double C inline | 2026-06 |
| v7 | 30.9min | ×4.2 vs v6 | `illinois_refine_adaptive` prec=64 SIMD | 2026-06 |
| v8 | ~29min | ~×1.06 vs v7 | prec_full=80 bits | 2026-06 |
| v9 | **26.6min** (turbo) | ~~×4 500~~ (non reproductible, corrigé le 11/11/2026) | `brent_refine_adaptive` C/mpfr 2 phases | 2026-06-12 |
| v10 | 23.7 min | ×1.12 vs v9 | W=8 workers forcés (hyper-threading) | 2026-06-12 |
| v11 | — | gain marginal (~3–5 %) | cache (fa, fb) scan→Brent : étape intermédiaire, absorbée dans v12 (pas de script dédié) | 2026-06 |
| v12 | 9.2 min | ×2.58 vs v10 | Illinois hybride 2 phases (`Z_rs_double` + 2 Newton `Z_arb`) | 2026-06-13 |
| v13 | 8.50 min | — | `T_SEUIL_PETIT_T`=65, rescan des segments en déficit, run T=5M | 2026-06-17/27 |
| v14 | 7.7 min hors rescan | ×1.10 vs v13 | cache RS `log_n`/`isqrt_n` | 2026-07-04 |
| v15 | 4.4 min hors rescan | ×1.93 vs v13 | 1 seul Newton pour t ≥ 20 000 → Objectif 2 atteint | 2026-07-04 |
| v16 | 1.6 min | ×2.75 vs v15 | `acb_dirichlet_hardy_z`, précision fixe 64 bits | 2026-08-08 |
| **V17** | **1,84 min** (distribué PC1+PC2) · 2 min 40 s (PC1 seul) | durcissement, pas un gain de vitesse | `consolider()`, journal d'échecs, checkpoints atomiques, `_elargir_bracket`, rescan décalé | **2026-11-03** (prod.) |

> Gains cumulés : les rapports « depuis v1 » comparaient 21 h (T=10 000) à des durées à T=100 000 ; référence retenue le 11/11/2026 : comparaison à T égal (v2 → v16 : ≈ ×7 490 à T=10 000), voir [[Etape-1-Calcul-des-zeros-non-triviaux]], « Gains cumulés à T égal ».

### Versions planifiées — historique (plan de juin 2026, **réalisé ou abandonné**)

| Ver. | Gain estimé (juin) | Algo clé prévu | Sort |
|---|---|---|---|
| v10 | ×1.6–1.9 | W=8 workers HT + cache (fa,fb) scan→Brent | réalisé : ×1.12 mesuré |
| v11 | ×1.3 | Scan vectorisé AVX2 (4 pts simultanés) | non réalisé (la v11 effective est le cache (fa, fb), gain marginal) |
| v12 | ×1.5–2 | Précision adaptative par t | remplacée par l'Illinois hybride 2 phases (9.2 min) |

**Cible Objectif 1 (< 5 min à T=100k) : atteinte dès v15 (4.4 min hors rescan), largement dépassée par v16 (1.6 min) et V17 (1,84 min distribué).**

---

## Leçons clés apprises

### Ce qui accélère vraiment

| Levier | Gain mesuré | Principe |
|---|---|---|
| Arb `hardy_z` vs mpmath | ×27 | double natif, 0 malloc |
| Illinois → Brent C | ×1.80 | ~4 iter vs ~6, même coût/iter |
| prec=64 bits (1 limb SIMD) | ×16 local | AVX2 sur 1 limb mpfr |
| W=4 parallèle | ×4 | post-fork, pas de GIL |

### Ce qui ne sert plus

| Levier | Pourquoi abandonné |
|---|---|
| Turbo CPU (governor performance) | ×1.05 seulement — bottleneck = mémoire MPFR, pas CPU |
| Newton/Halley | 2–3 évals/iter → neutre vs Brent 1 éval |
| Réduction N_termes | Invalide les signes Z_RS → faux zéros |
| `acb_dirichlet_hardy_z` | Plus lent que `arb_fpwrap_cdouble_hardy_z` (allocations) |

### Règles permanentes

- **STEP = 0.010 fixe** — loi de Wigner GUE : $\delta_{\min} \approx 0.030$ → STEP < $\delta_{\min}/3$
- **Charger `.so` POST-FORK** — GMP/MPFR ne se partagent pas cross-fork
- **N_termes = ⌊√(t/2π)⌋** — ne jamais tronquer
- **Passer (fa,fb) Python→C** — éviter 2 recalculs par zéro

---

## Objectifs en cours (11/11/2026)

- **Objectif 2** : RAG BrainVault (1258 passages), agent autonome — en cours.
- **Run V17 complet** sur [14 ; 1,77·10⁶] : validation de bout en bout, **optionnelle** (non jugée nécessaire au 05/11).
- **Publication du jeu de référence 5·10⁶** (10 016 474 zéros) : **décision à part**, non prise.

---

## Objectif 2 — Agent autonome de recherche

### Prérequis

- ✅ Objectif 1 atteint (< 5 min T=100k)
- ✅ Pipeline 100% fiable (0 zéro manquant, Turing automatisé)
- 🔄 BrainVault RAG : réingéré le 04/10/2026 (**1258 passages**), `rag_query.py` utilisable (`--k 4`) ; garde anti-hallucination en cours de validation

### Stack prévu

```
LlamaIndex + ChromaDB + sentence-transformers
Ollama local : mathstral · deepseek-coder:6.7b · qwen3:4b
n8n (orchestration workflows)
MCP + Subagents (Claude Code)
```

### Ce que l'agent fera

1. **Lancer des runs** automatiquement sur des segments T disjoints
2. **Valider** Turing-Backlund sans intervention humaine
3. **Publier** résultats sur `hprzeta.github.io/Riemann_Lab/`
4. **Générer** rapports versionnés → wiki + Proton Drive
5. **Collaborer** avec IA universitaires spécialisées (mathématiques)
6. **Explorer** pistes de preuve de l'Hypothèse de Riemann

### Architecture cible

```
compute_zeros_v12.py (< 5 min/segment)
        ↓
   Agent n8n / MCP
   ├── Validation Turing-Backlund
   ├── Push GitHub Pages
   ├── Génération rapport wiki
   └── Mail hprzeta@protonmail.com
        ↓
   BrainVault RAG
   ├── LlamaIndex + ChromaDB
   ├── Ollama mathstral
   └── Ingestion inbox-ia
        ↓
   Collaboration IA universitaires
```

### Formation en cours (Anthropic Skilljar)

| Cours | Statut | Lien Objectif |
|---|---|---|
| Claude Code 101 | ✅ pratiqué | Obj. 1 |
| Claude Code in Action | ✅ pratiqué | Obj. 1 |
| Building with API | 🔄 WIP | Obj. 2 |
| MCP Intro | ⏳ planifié | Obj. 2 |
| MCP Advanced | ⏳ planifié | Obj. 2 |
| Subagents | ⏳ planifié | Obj. 2 |

---

## Horizon — Objectif 3 (recherche formelle)

Une fois l'agent autonome opérationnel :

- **Lean 4** — formalisation des résultats numériques en preuves vérifiées
- **Exploration approaches** — étude des dernières tentatives de preuve de RH
  (approche spectrale, matrices aléatoires GUE, fonctions L, zéros de Selberg)
- **Publication** — rapport académique sur le pipeline + résultats T=1M+

---

## Voir aussi

- [[STACK]] — outils, matériel, formation détaillée
- [[JOURNAL]] — historique daté session par session
- [[Etape-1-Calcul-des-zeros-non-triviaux]] — détail technique v1→V17
- [[Formules_zeta]] — toutes les formules clés
- [Site du projet ↗](https://hprzeta.github.io/Riemann_Lab/)

---

*Roadmap.md · wiki racine · branche master · hprzeta · MAJ 2026-11-11 · 12 novembre 2026 (pages renommées sans accents : liens mis à jour, D26) · 207 lignes · 8 décembre 2026 (durée v12 à T=100 000 recalée sur le journal) · 8 décembre 2026 (v14 : durée précisée hors rescan)*
