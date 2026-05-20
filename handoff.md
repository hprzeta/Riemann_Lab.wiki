# Riemann_Lab — Handoff
> Dernière mise à jour : **19 mai 2026** — hprzeta  
> Branche active : `Riemann_Lab_IA` (Python) | `Riemann_Lab_C` (Phase C)

---

## 🗺️ Contexte général du projet

**Objectif principal :** Explorer l'Hypothèse de Riemann (HR) sous trois angles — numérique, mathématique, analytique.  
**Composante numérique immédiate :** Calculer les 10 000 premiers zéros non-triviaux de ζ(s) sur Re(s) = ½.  
**Long terme (Objectif 2) :** Agent IA autonome de recherche mathématique collaborant avec les IA universitaires.

| Élément | Valeur |
|---|---|
| Dépôt GitHub | `hprzeta/Riemann_Lab` |
| Branche Python | `Riemann_Lab_IA` ⭐ |
| Branche C | `Riemann_Lab_C` (Phase C — Illinois en C/libmpfr) |
| Branche test | `Riemann_Lab_Test` |
| Branche production | `main` |
| GitHub Pages | `https://hprzeta.github.io/Riemann_Lab/` |
| Wiki | `~/projet_zeta/Riemann_Lab.wiki/` — branche `master` |
| Python | `~/projet_zeta/zeta_env/` (Python 3.12) |
| Sources | `~/projet_zeta/src/calculs/optimisation/` |
| Mail | `hprzeta@protomail.com` |

---

## ✅ Ce qui fonctionne

### Code Python opérationnel

| Fichier | Rôle | Statut |
|---|---|---|
| `compute_zeros_v2.py` | Hardy-Z + Illinois + mpmath 50 dps | ✅ 10 142 zéros en 21h |
| `compute_zeros_v3.py` | Orchestrateur v3 — parallèle + Turing | ✅ opérationnel |
| `riemann_siegel.py` | Formule RS remplace mpmath.zeta() | ✅ ×50 détection |
| `theta_rapide.py` | θ(t) via Stirling — remplace loggamma | ✅ ×10 |
| `turing_validation.py` | N(T) Turing-Backlund | ✅ corrigé (formule avec e) |
| `parallel_scanner.py` | Multiprocessing.Pool 4 workers | ✅ |
| `riemann_siegel_batch.py` | Z(t) vectorisé NumPy/CuPy, fallback 3 niveaux | ✅ |
| `benchmark_15min.py` | Bench `--mode cpu/batch_cpu/batch_gpu` | ✅ |

### Données produites

| Fichier | Contenu |
|---|---|
| `zeros_zeta_T10000_20260424_205325.csv` | 10 142 zéros, T=9 998.85, Hardy-Z + Illinois 50 dps |
| `riemann_zeros.csv` | 20 zéros LMFDB (référence) |
| `zeros_intermediaire.csv` | 200 zéros partiels (ancienne version) |
| `resultats_zeta.csv` | 10 valeurs ζ(s) test |

### Infrastructure

- `animation_theta.html` — animation interactive θ(t), iframe wiki ✅
- `docs/index.html` — KaTeX auto-render, délimiteurs `$...$` ✅
- Wiki FR sur branche `master` du repo wiki ✅
- GPU GTX 960M actif (CuPy `cupy-cuda12x`, CUDA 12.2, bursts 30–50%) ✅
- Ollama : 3 modèles sur `/mnt/data` (mathstral, deepseek-coder, qwen3:4b) ✅
- nvtop recompilé depuis les sources ✅

---

## 📊 Benchmarks (16 mai 2026 — séquentiel après reboot NVIDIA)

| Mode | Zéros / 15 min | Vitesse | Gain vs CPU |
|---|---|---|---|
| CPU scalaire | ~604 | 0.67 z/s | référence |
| **BATCH_CPU** ✅ | **3 231** | **3.59 z/s** | **×5.3** |
| BATCH_GPU | 3 051 | 3.39 z/s | ×5.1 |

**Goulot :** Illinois mpmath = 80–90% du temps → **Phase C** pour ×5–10 supplémentaire.

```
Temps total = Détection Z(t) [10-20%]  +  Affinage Illinois [80-90%]
                    ↑                              ↑
         GPU ×10 (bursts 30-50%)          CPU pur — mpmath non GPU
```

---

## ⚠️ Formules critiques — erreurs à ne JAMAIS reproduire

```
N(T) = T/(2π) · ln(T/2πe)    ← le 'e' est OBLIGATOIRE dans 2πe

STEP = min(2π / (5·ln(T_max/2π)), 0.10)

Z(t) = 2·Σ cos(θ(t) − t·ln n)/√n + R(t),   N = ⌊√(t/2π)⌋

θ(t) = (t/2)·ln(t/2π) − t/2 − π/8 + 1/(48t) + 7/(5760t³) + O(t⁻⁵)

Précision : détection=float64 | Z_fast=35 dps | Illinois=50 dps
```

---

## 📋 Wiki — état des pages

| Page | Statut |
|---|---|
| Home.md | ✅ à jour |
| Parcours complet (niveaux 0→5) | ✅ |
| Guide Git & GitHub | ✅ |
| Guide VSCode | ✅ |
| Tableau symboles mathématiques | ✅ |
| Phase Optimisation — compute_zeros_v3 | ✅ |
| Partie 1 — La Théorie Étape 1 | ✅ |
| **Étape 1 — Calcul des zéros (v1→v2→v3)** | 🟡 En cours |
| **Partie 2 — Z(t), zéros non-triviaux** | ⚪ À créer |

**Fix wiki en attente :**
- [ ] Corriger lien PDF cassé dans `Phase-Optimisation-_-compute_zeros_v3.md`
- [ ] Corriger contenu "Étape 1" (lien mort)
- [ ] `git push origin master`

---

## 🖥️ Matériel

| Composant | Valeur |
|---|---|
| CPU | Intel i7, 4 cœurs |
| RAM | 8 GB + 16 GB swap |
| GPU calcul | NVIDIA GeForce GTX 960M — 4 GB VRAM, CUDA 12.2, Compute 5.0 |
| GPU affichage | Intel HD Graphics 620 |
| OS | Ubuntu 24 LTS, VSCode, Python 3.12 |
| Disque /mnt/data | 651 GB, 43 GB utilisés, 576 GB libres |

**Règle nvtop :** lire le **graphe historique** (haut de l'écran), pas la colonne GPU% par processus.

---

## 🔜 Prochaines étapes

### Immédiat (fin Phase 1 — T=10 000)

- [ ] Valider complétude Turing-Backlund sur les 10 142 zéros existants
- [ ] Comparaison détaillée avec tables Odlyzko et LMFDB (zéros 1 à 10 142)
- [ ] Ajouter visualisations Python dans `/docs` (GUE, espacement, densité)
- [ ] Compléter Partie 2 du wiki (Z(t), zéros non-triviaux)
- [ ] Fix lien PDF cassé + push wiki

### Phase C — Illinois en C/libmpfr

- [ ] `sudo apt install libmpfr-dev libgmp-dev`
- [ ] Implémenter `illinois_mpfr.c` sur branche `Riemann_Lab_C`
- [ ] Valider sur 10 premiers zéros (Δ < 1e-12 vs LMFDB)
- [ ] Benchmark Illinois C vs mpmath (sur 100 zéros)
- [ ] Intégrer dans v3 via ctypes (fallback mpmath si .so absent)
- [ ] Rapport de transition v3→v4 (`.md` + PDF pdflatex — même structure que v2→v3)
- [ ] Explorer `python-flint` / Arb (arithmétique certifiée, base Odlyzko-Schönhage)

### Objectif 2 — Agent IA autonome

- [ ] `pip install llama-index chromadb sentence-transformers`
- [ ] Ingérer wiki + PDFs + code dans ChromaDB (`~/projet_zeta/brain/`)
- [ ] Lancer Flowise : `npx flowise start` → connecter Ollama + ChromaDB
- [ ] `ollama pull deepseek-math:7b && ollama pull phi3:mini`
- [ ] Connecter MCP Context7 dans Claude
- [ ] Cours Anthropic Skilljar : Claude Code 101 → MCP → Subagents → Agent Skills
- [ ] Fix lien PDF wiki + push

---

## 🗂️ Architecture des branches Git

| Branche | Rôle |
|---|---|
| `Riemann_Lab_IA` ⭐ | Python, wiki, docs, benchmarks, SKILL.md |
| `Riemann_Lab_C` | Phase C : C/libmpfr, Illinois accéléré, ASM |
| `Riemann_Lab_Test` | Tests ponctuels |
| `main` | Production stable |

---

## 🤖 Stack Second Cerveau IA

### LLM locaux (Ollama)

```
OLLAMA_MODELS=/mnt/data/ollama
OLLAMA_CUDA=1

Installés : mathstral · deepseek-coder · qwen3:4b
À installer : deepseek-math:7b · phi3:mini
```

### LLM en ligne

| Outil | Usage |
|---|---|
| **Claude** | Cerveau principal — mémoire, maths longues, structure |
| **Perplexity** | Recherche web + arXiv + prépublications |
| **Kimi** | Lecture PDFs longs (Titchmarsh, Odlyzko) |
| **DeepSeek** | Raisonnement mathématique alternatif |

### Pipeline RAG (à déployer)

```
Sources → LlamaIndex → ChromaDB → requêtes sémantiques
Sources : wiki .md · PDFs · code src/ · YouTube transcripts · LMFDB
```

### Automatisation

| Outil | Rôle | Statut |
|---|---|---|
| Flowise | Second Cerveau visuel (Ollama + ChromaDB drag & drop) | 🔜 Fin Obj.1 |
| n8n | Automatisation GitHub → mail → publication | 🔜 Obj.2 |
| Activepieces | Notifications légères | 🔜 Obj.2 |
| claw-code | Agent CLI (Rust, supporte Ollama + skills locaux) | 🔜 Obj.2 |

### Skills Claude

| Skill | Statut | Rôle |
|---|---|---|
| `riemann-lab` | ✅ | KaTeX, wiki, Python, Git |
| `zeta-lab` (SKILL.md) | ✅ v0.2.0 | État v3, formules, benchmarks |
| `phase-c-illinois` | ✅ Nouveau | Illinois C/libmpfr — Phase C |
| `knowledge_base_obj2` | ✅ Nouveau | Base entraînement agent IA |

---

## 🔗 Références

| Ressource | Lien |
|---|---|
| Site du projet | https://hprzeta.github.io/Riemann_Lab/ |
| LMFDB | https://lmfdb.org/zeros/zeta/ |
| Odlyzko & Schönhage 1988 | https://doi.org/10.1090/S0002-9947-1988-0936813-0 |
| Turing 1953 | https://doi.org/10.1112/plms/s3-3.1.99 |
| Titchmarsh | https://archive.org/details/theoryofriemann00titc |
| arXiv math.NT | https://arxiv.org/list/math.NT/recent |

---

## 🚀 Reprendre la prochaine session

> **État au 19 mai 2026 :**
> - 10 142 zéros calculés ✅, validation LMFDB OK ✅
> - GPU GTX 960M actif ✅, BATCH_CPU = 3.59 z/s ✅
> - Skills mis à jour : `SKILL.md` v0.2.0, `SKILL_phase_c.md`, `knowledge_base_obj2.md` ✅
> - handoff.md mis à jour ✅
> - Ollama : 3 modèles sur /mnt/data ✅

**Reprendre avec :**
1. **Phase C** — démarrer `illinois_mpfr.c` sur branche `Riemann_Lab_C`
2. **Fin Phase 1** — valider Turing-Backlund sur 10 142 zéros + comparaison Odlyzko
3. **Second Cerveau** — `pip install llama-index chromadb sentence-transformers`
4. **Wiki fix** — lien PDF cassé + push master

<!-- Mettre à jour cette section avant de fermer Claude -->
