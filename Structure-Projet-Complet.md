> **Fichier :** Structure-Projet-Complet.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-06-13

# 🗂️ Structure Complète du Projet — Riemann_Lab

> Version wiki enrichie de la structure générale — rôles détaillés, liens wiki, arbre complet.
> Source : `README.md` (branche `Riemann_Lab_IA`) + `Arbre_dossiers_projet.md` (mise à jour juin 2026).

---

## 1. Les 6 lieux du projet

Avant l'arbre, comprendre la géographie du projet (voir [[ORGANISATION_FICHIERS]]) :

| # | Lieu | Versionné | Description |
|---|------|-----------|-------------|
| 1 | **Local** `~/projet_zeta/` | ❌ | Logs, Handoff, brouillons — état volatil |
| 2 | **Repo principal** `hprzeta/Riemann_Lab` | ✅ | Code, site, config, skills |
| 3 | **Wiki** `Riemann_Lab.wiki` (master) | ✅ | Documentation lisible, cours, JOURNAL |
| 4 | **Skills Claude Code** `~/.claude/skills/` | ✅ via repo | Skills exécutés en terminal |
| 5 | **Skill Claude.ai** `/mnt/skills/user/riemann-lab/` | géré à part | Skill web read-only |
| 6 | **Fichiers projet Claude.ai** | ❌ snapshot | Copie cherchable — pas source de vérité |

---

## 2. Arbre des dossiers — `~/projet_zeta/`

```
~/projet_zeta/
│
├── .claude/                            ← config Claude Code (local + versionné .claude/skills/)
│   ├── settings.local.json             ← config locale (gitignorée)
│   └── skills/                         ← skills versionnés (branche Riemann_Lab_IA)
│       ├── phase-c-illinois/           ← skill Phase C (libmpfr, Illinois C)
│       │   └── SKILL.md
│       ├── riemann-code-review/        ← skill revue de code Python/C
│       │   └── SKILL.md
│       ├── riemann-lab/                ← skill principal (KaTeX, wiki, Python, Git)
│       │   └── SKILL.md
│       ├── riemann-security-review/    ← skill audit sécurité
│       │   └── SKILL.md
│       └── riemann-statusbar/          ← monitoring tokens Claude Code
│           └── SKILL.md
│
├── calculs/                            ← résultats de runs (hors git si gros CSV)
│   ├── v4_1_T100000_20260610_073115/   ← run T=100k v1 (137 904 zéros)
│   ├── v4_1_T100000_20260610_105148/   ← run T=100k v2 (138 039 zéros · 68 manquants)
│   ├── v4_1_T10000_20260610_103409/    ← run T=10k v2 (10 141 zéros ✅ Turing complet)
│   └── v5_T650_*/                      ← anciens runs v5 prototypage
│
├── config/
│   └── zeros_config.yaml               ← paramètres T, STEP, workers, précision
│
├── docs/                               ← GitHub Pages (branch Riemann_Lab_IA)
│   ├── images/
│   │   ├── header_riemann_lab.svg      ← logo animé (wiki + GitHub Pages) ⭐
│   │   └── logo_riemann_lab.png
│   ├── animation_theta.html            ← θ(t), Z(t), Backlund
│   ├── animation_distribution_zeros.html
│   ├── animation_gamma.html
│   ├── animation_mur_latence.html
│   ├── animation_plan_complexe.html
│   ├── animation_produit_eulerien.html
│   ├── animation_series_dirichlet.html
│   ├── animation_zeros_non_triviaux.html
│   └── index.html                      ← page principale GitHub Pages ⭐
│
├── handoff/                            ← hors git (local uniquement)
│   └── Handoff.md                      ← état courant session ("REPRENDRE ICI") ⭐
│
├── logs/                               ← logs de run (*.log gitignorés)
│   └── run_T100000_*.log
│
├── pdf/
│   ├── cours/                          ← PDF des cours niveaux 0–5
│   │   ├── niveau-0-prerequis.pdf … niveau-5-expert.pdf
│   │   ├── Bibliotheques.pdf
│   │   └── Formules_zeta.pdf
│   └── optimisation/                   ← rapports d'analyse des versions
│       ├── analyse_problemes_v2_v3_phase0.pdf
│       ├── analyse_problemes_v3_v4.pdf
│       └── Riemann_Lab_Optimisation.pdf
│
├── Riemann_Lab.wiki/                   ← wiki (dépôt séparé — master)
│   └── [voir §4 ci-dessous]
│
├── scripts/
│   ├── ia_prompts/
│   │   └── ia_prompts_riemann_lab_complet.md   ← archive prompts Claude Code
│   ├── zeta_turbo_on.sh                ← ⭐ OBLIGATOIRE avant tout run
│   ├── zeta_turbo_off.sh               ← restaure CPU governor + swappiness
│   ├── zeta_run.sh                     ← run standard (turbo → calcul → turbo_off)
│   └── capture.sh                      ← log sessions Claude Code → .md
│
├── src/
│   ├── calcul_zeta.py                  ← calcul de base (pédagogique)
│   ├── compute_zeros_v1.py             ← v1 référence (mpmath pur, 1 worker)
│   ├── compute_zeros_v2.py             ← v2 référence — NE PAS MODIFIER
│   ├── compute_zeros_v3.py             ← v3 Phase 0 orchestrateur
│   ├── compute_zeros_v4.py             ← v4 Phase C hybride — NE PAS MODIFIER
│   ├── compute_zeros_v4_1.py           ← ⭐ ACTIF (STEP adaptatif + Arb + Illinois C)
│   ├── compute_zeros_v5.py             ← Voie B pure — NE PAS MODIFIER
│   ├── optimisation/
│   │   ├── c_modules/
│   │   │   ├── illinois_mpfr.c         ← ⭐ Illinois C/libmpfr PREC=170
│   │   │   ├── illinois_mpfr.h
│   │   │   ├── illinois_mpfr.so        ← .so compilé (chargé post-fork)
│   │   │   ├── z_function.c            ← Z(t) en C
│   │   │   ├── Makefile
│   │   │   └── CLAUDE.md               ← règles C/libmpfr pour Claude Code
│   │   ├── arb_wrapper.py              ← Arb/FLINT ×27 vs mpmath.siegelz
│   │   ├── parallel_scanner.py         ← segmentation + multiprocessing
│   │   ├── riemann_siegel_batch.py     ← Z(t) vectorisé numpy
│   │   └── turing_validation.py        ← Turing-Backlund post-calcul
│   ├── ia/                             ← Objectif 2 (à venir)
│   └── tests/
│       └── cours/                      ← scripts pédagogiques n0–n5
│
├── zeta_env/                           ← venv Python 3.12 (gitignorée)
│
├── CLAUDE.md                           ← ⭐ règles permanentes projet (4 branches sync)
├── CONTRIBUTING.md
└── README.md
```

---

## 3. Rôle des fichiers clés

### Scripts de calcul

| Fichier | Statut | Rôle | Doc wiki |
|---------|--------|------|----------|
| `compute_zeros_v4_1.py` | ⭐ ACTIF | Pipeline principal (Z vectorisé + Arb + Illinois C) | [[Etape-1-Calcul-des-zéros-non-triviaux]] |
| `arb_wrapper.py` | ⭐ actif | Interface Python → Arb/FLINT `arb_cdouble_hardy_z` | [[Bibliotheques]] |
| `illinois_mpfr.c` + `.so` | ⭐ actif | Raffinement C/libmpfr PREC=170 (chargé post-fork) | [[Phase-C-compute_zeros_v4]] |
| `turing_validation.py` | actif | Validation Turing-Backlund N(T) | [[Etape-1-Calcul-des-zéros-non-triviaux]] |
| `compute_zeros_v2.py` | archivé | Référence v2 — NE PAS MODIFIER | [[Phase-Optimisation-compute_zeros_v3]] |

### Scripts système

| Script | Rôle | Quand l'utiliser |
|--------|------|-----------------|
| `zeta_turbo_on.sh` | Arrête 7 services · CPU perf · swappiness=10 | **Avant tout run** |
| `zeta_turbo_off.sh` | Restaure l'état normal | **Après tout run** |
| `zeta_run.sh` | Enchaîne turbo_on → calcul → turbo_off | Run standard |

### Fichiers de configuration

| Fichier | Rôle |
|---------|------|
| `CLAUDE.md` (racine) | Règles permanentes pour Claude Code — synchronisé 4 branches |
| `zeros_config.yaml` | Paramètres T, STEP, workers, PREC |
| `.mcp.json` | ⚠️ Secret — JAMAIS committer (gitignorée, tokens MCP GitHub) |

---

## 4. Structure du wiki (`Riemann_Lab.wiki/`)

Le wiki est un **dépôt séparé** (`master`). **Toutes les pages sont à la racine** (pas de sous-dossiers — limitation GitHub Wiki).

### Pages de référence

| Page wiki | Rôle | Type |
|-----------|------|------|
| [[Home]] | Accueil, navigation, état d'avancement | Navigation |
| [[ORGANISATION_FICHIERS]] | Carte des 6 lieux du projet | Référence |
| [[STACK]] | Outils, roadmap, matériel, formation | Référence stable |
| [[JOURNAL]] | Historique daté append-only | Mémoire long terme |
| [[Formules_zeta]] | Référence mathématique canonique (§1–§19+) | Maths |
| [[Bibliotheques]] | Arb/FLINT, mpmath, libmpfr, libgmp | Technique |
| [[Arbre_dossiers_projet]] | Arbre des dossiers (version courte) | Structure |

### Pages de cours

| Page wiki | Niveau | Thèmes |
|-----------|--------|--------|
| [[niveau-0-prerequis]] | 0 | Nombres complexes, module, argument |
| [[niveau-1-series]] | 1 | Séries, convergence, ζ(s) = Σ 1/nˢ |
| [[niveau-2-analyse-complexe]] | 2 | Holomorphie, Cauchy, prolongement analytique |
| [[niveau-3-gamma-dirichlet]] | 3 | Γ(s), produit eulérien, équation fonctionnelle |
| [[niveau-4-zeta]] | 4 | Z(t), θ(t), Riemann-Siegel, détection numérique |
| [[niveau-5-expert]] | 5 | TNP, GUE, fonctions L, cryptographie |

### Pages de résultats et rapports

| Page wiki | Contenu |
|-----------|---------|
| [[Etape-1-Calcul-des-zéros-non-triviaux]] | Pipeline v4.1 · 10 141 zéros · Turing complet |
| [[Rapport_validation_T10000]] | Validation formelle T=10 000 |
| [[analyse_problemes_v4_1_v5]] | Rapport de transition v4.1 → v5 |
| [[Plancher-Hardware-Architecture]] | Limites hardware · mur de latence · projections |

### Guides opérationnels

| Page wiki | Contenu |
|-----------|---------|
| [[Guide-Git-GitHub]] | Workflow git détaillé, branches, commits, wiki |
| [[Guide-VSCode-Bonnes-Pratiques]] | VS Code, espace de travail, extensions |
| [[Bonnes-Pratiques-Claude-Code]] | Gestion tokens, `/clear`, cache, skills |
| [[Prompts-Claude-Code]] | Archive des prompts Claude Code efficaces |

---

## 5. Fichiers générés (non versionnés)

| Type | Localisation | Description |
|------|-------------|-------------|
| `*.log` | `~/projet_zeta/logs/` | Logs de run — gitignorés |
| `calculs/v*/zeros_*.csv` | `~/projet_zeta/calculs/` | CSV des zéros calculés |
| `Handoff.md` | `~/projet_zeta/handoff/` | État courant session (local uniquement) |
| `*.pyc`, `__pycache__/` | partout | Bytecode Python — gitignorés |
| `zeta_env/` | `~/projet_zeta/` | Venv Python 3.12 — gitignorée |
| PDFs cours | `~/projet_zeta/pdf/cours/` | Générés via `build_pdf_riemann.sh` (pandoc+xelatex) |

---

## 6. Branches du dépôt principal

| Branche | Rôle | Contenu principal |
|---------|------|------------------|
| `Riemann_Lab_IA` ⭐ | Développement principal | `src/`, `docs/`, `.claude/skills/` |
| `Riemann_Lab_C` | Optimisation C | `src/optimisation/c_modules/` |
| `Riemann_Lab_Test` | Expérimentations | Tests, CodeSpaces |
| `main` | Production stable | Merge depuis IA |
| `inbox-ia` (orpheline) | Ingestion documents | Docs pour lecture par Claude |
| `session` (orpheline) | Handoff versionné | `Handoff.md` uniquement |

---

## Voir aussi

- [[ORGANISATION_FICHIERS]] — règles de décision "où va quoi"
- [[Arbre_dossiers_projet]] — arbre complet mis à jour
- [[STACK]] — roadmap, outils, matériel
- [[Guide-Git-GitHub]] — workflow git complet
- [[Plancher-Hardware-Architecture]] — limites hardware et projections

---

*Structure-Projet-Complet.md · wiki racine · branche master · hprzeta · MAJ 2026-06-13 · 160 lignes*
