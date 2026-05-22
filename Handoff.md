# Riemann_Lab — Handoff
> Dernière mise à jour : 18 mai 2026 — hprzeta  
> Branche active : `Riemann_Lab_IA`  
> Branche C : `Riemann_Lab_C` (renommée depuis `phase-C-core` le 18 mai 2026)

---

## 🗺️ Contexte général du projet

**Objectif principal :** Explorer l'Hypothèse de Riemann (HR) sous trois angles — numérique, mathématique, analytique.  
**Composante numérique immédiate :** Calculer les 10 000 premiers zéros non-triviaux de ζ(s) sur Re(s) = ½.  
**Long terme (Objectif 2) :** Agent IA autonome de recherche mathématique collaborant avec les IA universitaires.

| Élément | Valeur |
|---|---|
| Dépôt GitHub | `hprzeta/Riemann_Lab` |
| Branche développement Python | `Riemann_Lab_IA` ⭐ |
| Branche développement C | `Riemann_Lab_C` (Phase C — Illinois en C/libmpfr) |
| Branche test | `Riemann_Lab_Test` |
| Branche production | `main` |
| GitHub Pages | `https://hprzeta.github.io/Riemann_Lab/` (depuis `/docs` sur `Riemann_Lab_IA`) |
| Wiki (dépôt séparé) | `~/projet_zeta/Riemann_Lab.wiki/` — branche `master` |
| Environnement Python | `~/projet_zeta/zeta_env/` (Python 3.12) |
| Sources optimisation | `~/projet_zeta/src/calculs/optimisation/` |
| Mail projet | `hprzeta@protomail.com` |

---

## ✅ Ce qui fonctionne

### Code Python opérationnel

| Fichier | Rôle | Statut |
|---|---|---|
| `compute_zeros_v2.py` | Z(t) + affinage Illinois + mpmath 50 dps | ✅ 10 142 zéros en 21h |
| `compute_zeros_v3.py` | Orchestrateur v3 — parallèle + Turing | ✅ opérationnel |
| `riemann_siegel.py` | Formule RS remplace mpmath.zeta() | ✅ ×50 vs v2 |
| `theta_rapide.py` | θ(t) via Stirling — remplace loggamma | ✅ ×10 vs v2 |
| `turing_validation.py` | N(T) Turing-Backlund — complétude garantie | ✅ corrigé |
| `parallel_scanner.py` | Multiprocessing.Pool 4 workers | ✅ opérationnel |
| `riemann_siegel_batch.py` | Z(t) vectorisé NumPy/GPU, fallback 3 niveaux | ✅ opérationnel |
| `benchmark_15min.py` | Bench comparatif `--mode cpu/batch_cpu/batch_gpu` | ✅ opérationnel |

### Infrastructure & affichage
- `animation_theta.html` — animation interactive θ(t), intégrée via iframe dans le wiki ✅
- `docs/index.html` — KaTeX auto-render opérationnel avec délimiteurs `$...$` ✅
- Wiki FR en cours sur branche `master` du repo wiki ✅
- **KaTeX : utiliser `\text{Im}` et `\text{Re}` — jamais `\operatorname`** ✅
- `plt.show()` → remplacé par `plt.savefig()` + `plt.close()` (non bloquant) ✅
- nvtop recompilé depuis les sources (support NVIDIA uniquement, sans Intel) ✅

### GPU GTX 960M — opérationnel depuis le 16 mai 2026
- `sudo prime-select nvidia && sudo reboot` exécuté ✅
- CuPy réinstallé : `cupy-cuda12x` (CUDA 12.2 / Compute 5.0) ✅
- GPU active, bursts 30–50% visibles dans le graphe historique nvtop ✅

---

## 📊 Résultats benchmark (tests séquentiels — 16 mai 2026)

> Tests **équitables** : un seul mode à la fois après reboot NVIDIA.

| Mode | Zéros / 15 min | Vitesse | t atteint | Gain vs CPU |
|---|---|---|---|---|
| CPU scalaire (référence) | ~604 | ~0.67 z/s | 944 | — |
| **BATCH_CPU** ✅ | **3 231** | **3.59 z/s** | 4 164 | **×5.3** |
| **BATCH_GPU** ✅ | **3 051** | **3.39 z/s** | 4 596 | **×5.1** |

**Observation clé :** BATCH_CPU ≈ BATCH_GPU — la GTX 960M n'apporte pas de gain supplémentaire.  
**Pourquoi ?** L'affinage Illinois (mpmath, CPU pur) représente **80–90% du temps total**.  
La GPU n'accélère que la détection Z(t) (10–20% du temps).

```
Temps total = Détection Z(t) [10–20%]  +  Affinage Illinois [80–90%]
                    ↑                              ↑
         GPU ×10 ici (bursts 30–50%)      CPU pur — mpmath non portable GPU
```

---

## ⚠️ Formules critiques — erreurs à ne jamais reproduire

### ✅ Formule N(T) CORRECTE
```
N(T) = T/(2π) · ln(T/2πe)
```
Le **`e`** dans `2πe` est obligatoire. Sans lui :

| T | N(T) correct | N(T) sans `e` | Erreur |
|---|---|---|---|
| 10 000 | 10 142 | ~7 300 | −28% |
| 100 000 | **138 067** | ~49 346 | **−64%** |

> ⚠️ L'absence du `e` conduisait à projeter 10h pour T=100 000 ; le temps réel est 20–40h sans batch.

### STEP sécurisé (évite les zéros manquants)
```
STEP = min(2π / (5·ln(T_max/2π)), 0.10)
```

### Formule Riemann-Siegel
```
Z(t) = 2·Σ cos(θ(t) − t·ln n)/√n  +  R(t),   N = ⌊√(t/2π)⌋
```

### θ(t) asymptotique (Stirling)
```
θ(t) = (t/2)·ln(t/2π) − t/2 − π/8 + 1/(48t) + 7/(5760t³) + O(t⁻⁵)
```

---

## 🗂️ Architecture du projet

```
~/projet_zeta/
├── zeta_env/                          # venv Python 3.12
└── src/calculs/optimisation/
    ├── compute_zeros_v2.py            # v2 — référence (21h)
    ├── compute_zeros_v3.py            # v3 — orchestrateur principal
    ├── theta_rapide.py                # θ(t) asymptotique
    ├── riemann_siegel.py              # Z(t) formule RS
    ├── riemann_siegel_batch.py        # Z(t) vectorisé NumPy/GPU
    ├── parallel_scanner.py            # 4 workers multiprocessing
    ├── turing_validation.py           # N(T) Turing-Backlund
    └── benchmark_15min.py             # bench comparatif

~/projet_zeta/Riemann_Lab.wiki/        # Wiki cloné (branche master)

Outputs par run :
calculs/v3_T{TMAX}_{date}/
├── zeros_v3_T{TMAX}_{date}.csv
├── zeros_v3_T{TMAX}_{date}.png       # 3 graphiques
└── execution_v3_T{TMAX}_{date}.log

Rapports PDF (LaTeX via pdflatex) :
pdf/optimisation/analyse_problemes_v2_v3_phase0.pdf
```

---

## 📋 Wiki — état des pages

| Page | Statut |
|---|---|
| Home.md | ✅ à jour (16 mai 2026) |
| Parcours complet (niveaux 0→5) | ✅ |
| Documentation générale projet ζ(s) | ✅ |
| Guide Git & GitHub | ✅ |
| Guide VSCode | ✅ |
| Tableau symboles mathématiques | ✅ |
| Étape 1 — Calcul des zéros (v1→v2→v3) | 🟡 En cours |
| Phase Optimisation — compute_zeros_v3 | ✅ mis à jour 16 mai 2026 |
| Partie 1 — La Théorie Étape 1 | ✅ |
| **Partie 2 — Z(t), zéros non-triviaux** | ⚪ **À créer** |
| Étape 2 — Visualisations avancées | ⚪ À venir |
| Étape 3 — IA (ZetaCoeffNet…) | ⚪ À venir |
| Étape 4 — Preuves formelles Lean 4 | ⚪ À venir |

**Fix wiki en attente :**
- Corriger lien PDF cassé dans `Phase-Optimisation-_-compute_zeros_v3.md`
- Corriger contenu "Étape 1" (lien mort)
- `git push wiki` après correction

---

## 🖥️ Matériel

| Composant | Valeur |
|---|---|
| CPU | Intel i7, 4 cœurs |
| RAM | 8 GB + 16 GB swap |
| GPU affichage | Intel HD Graphics 620 |
| GPU calcul | NVIDIA GeForce GTX 960M — 4 GB VRAM |
| CUDA | 12.0 / 12.2 — Compute Capability 5.0 |
| OS | Ubuntu, VSCode, Python 3.12 |

**Règle nvtop :** toujours lire le **graphe historique du haut** (fiable), pas la colonne GPU% par processus (trompeuse — bursts ~50ms invisibles à l'échantillonnage 2s).

---

## 🔜 Ce qui reste à faire

### Immédiat — Objectif 1 (10 000 zéros)
- [ ] Finaliser le run `compute_zeros_v3` à T=10 000 (🟠 en calcul)
- [ ] Valider la complétude Turing-Backlund sur les 10 142 zéros
- [ ] Comparer avec les tables d'Odlyzko et la base LMFDB
- [ ] Ajouter les visualisations Python dans `/docs`
- [ ] Compléter Partie 2 du wiki (Z(t), zéros non-triviaux)
- [ ] Fix lien PDF cassé + push wiki

### Phase C — Accélération Illinois (prochaine version v4)
- [ ] Module C avec `libmpfr` → ×5–10 supplémentaire sur l'affinage
- [ ] Phase Arb → `python-flint`, version partielle Odlyzko-Schönhage
- [ ] Rapport de transition v3→v4 (format `.md` + PDF LaTeX — même structure que `analyse_problemes_v2_v3_phase0`)

### Objectif 2 — Agent IA autonome
- [ ] Cours Anthropic Skilljar : Claude Code 101 → Claude Code in Action (intégration `~/projet_zeta/src/`)
- [ ] MCP intro + avancé → connexion GitHub / wiki / outils
- [ ] Subagents → délégation tâches zêta/Turing/R-S
- [ ] Agent Skills → routines réutilisables
- [ ] Agent capable de : publier sur `hprzeta.github.io/Riemann_Lab/`, générer rapports v→v+1, envoyer résultats à `hprzeta@protomail.com`, collaborer avec IA universitaires spécialisées

### 🤖 Stack complète — Second Cerveau IA

---

#### 1. LLM — Modèles locaux (via Ollama)

> Tous les modèles sont sur `/mnt/data/models_ia/ollama/` — configuré via `OLLAMA_MODELS` dans `.bashrc`.  
> GPU forcé via `OLLAMA_CUDA=1` dans `.bashrc`.  
> ⚠️ **Un seul modèle à la fois** — 4 GB VRAM GTX 960M.

| Modèle | Taille | Statut | Rôle | Priorité |
|---|---|---|---|---|
| `mathstral:latest` | 4.1 GB | ✅ installé | Maths + ζ(s) — raisonnement symbolique | 1 |
| `deepseek-coder:6.7b` | 3.8 GB | ✅ installé | Code Python/C — génération et debug | 2 |
| `qwen3:4b` | ~2.5 GB | ✅ installé | Polyvalent rapide — tâches légères et code | 3 |
| `deepseek-math:7b` | ~3.8 GB | 🔜 À installer | **Meilleur raisonnement math pur** | 4 |
| `phi3:mini` | ~2.3 GB | 🔜 À installer | Modèle ultra-léger — réponses rapides | 5 |

```bash
# Installer les 2 manquants
ollama pull deepseek-math:7b
ollama pull phi3:mini
```

**Configuration `.bashrc` validée (19 mai 2026) :**
```bash
export OLLAMA_MODELS=/mnt/data/models_ia/ollama   # ✅ modèles sur /mnt/data
export OLLAMA_CUDA=1                               # ✅ GPU NVIDIA forcé
export PATH="$HOME/.local/bin:$PATH"              # ✅ binaires locaux
```

**Espace disque `/mnt/data` :**
```
Partition : /dev/sda4 — 651 GB total — 43 GB utilisés — 576 GB libres
Modèles actuels : ~10 GB utilisés (3 modèles)
Après install complète : ~24 GB utilisés (5 modèles)
```

**Note canirun.ai :** le site détecte GTX 960 2 GB (erreur WebGPU) → utiliser GTX 970 4 GB dans le dropdown pour une estimation correcte.

#### LLM en ligne (pas d'installation — utiliser via navigateur)

| Outil | Usage dans le projet |
|---|---|
| **Claude*** | Cerveau principal de session — mémoire, structure, maths longues |
| **Perplexity*** | Recherche web + arXiv + prépublications récentes |
| **Kimi*** | Lecture de longs documents PDF (Titchmarsh, Odlyzko) |
| **DeepSeek*** | Raisonnement mathématique alternatif |
| `canirun.ai` | Vérifier si un modèle tourne sur GTX 960M avant de le télécharger |
| `whichllm` | Comparer les LLM pour choisir le bon pour chaque tâche |

#### LLM — Objectif 2 uniquement

| Outil | Rôle futur |
|---|---|
| **LM Studio** | GUI desktop + API OpenAI-compatible → LangChain, CrewAI, AutoGen |
| **Cursor** | IDE IA — si VSCode + Claude ne suffit plus |
| **llm council** | Faire débattre plusieurs LLM — agent collaboratif multi-modèles |

---

#### 2. Skills Claude

| Skill | Statut | Rôle |
|---|---|---|
| `riemann-lab` | ✅ en place | Mémoire projet — KaTeX, wiki, Python, Git |
| `code-review` | 🔜 À activer | Audit automatique du code Python/C |
| `security-review` | 🔜 À activer | Vérification sécurité des scripts |
| `skills.sh` | 🔜 À explorer | Dépôt de skills communautaires pour Claude |
| `mattpocock/skills` | 🔜 Objectif 2 | Skills TypeScript — interface web de l'agent futur |

---

#### 3. MCP (Model Context Protocol)

| Outil | Statut | Rôle |
|---|---|---|
| **Context7** | 🔜 À connecter | Injecte la doc à jour (mpmath, numpy, LlamaIndex) dans Claude |

```bash
# Connexion via le menu MCP de Claude
# → chercher "Context7" → connecter
```

---

#### 4. RAG — Second Cerveau (pipeline d'ingestion)

| Outil | Statut | Rôle |
|---|---|---|
| **LlamaIndex** | 🔜 À installer | RAG simple — ingérer PDFs + wiki + GitHub |
| **ChromaDB** | 🔜 À installer | Base vectorielle locale — `~/projet_zeta/brain/` |
| **sentence-transformers** | 🔜 À installer | Embeddings locaux CPU/GPU |
| **LangChain** | 🔜 Objectif 2 | Framework agent complet — plus complexe que LlamaIndex |

```bash
pip install llama-index chromadb sentence-transformers
```

Sources à ingérer : wiki Riemann_Lab · PDFs (Titchmarsh, Odlyzko, rapports) · code src/ · transcripts YouTube (3Blue1Brown, etc.) · LMFDB

---

#### 5. Tools & Automatisation

| Outil | Statut | Rôle |
|---|---|---|
| **Manim** | 🔜 À installer | Animations mathématiques pro (style 3Blue1Brown) — visualiser ζ(s), Z(t) |
| **airllm** | 🔜 À installer | Faire tourner des gros LLM en 8 GB RAM par segmentation mémoire |
| **n8n** (Docker) | 🔜 Objectif 2 | Automatisation no-code : GitHub → mail → calculs → publication |
| **Flowise** | 🔜 Fin Obj 1 | ⭐ Low-code pour construire le Second Cerveau visuellement — Ollama + ChromaDB en drag & drop |
| **Activepieces** | 🔜 Objectif 2 | Automatisation simple open-source (alternative Zapier) — notifications, publications |
| **llmfit** | 🔜 Objectif 2 | Fine-tuning LLM sur tes données zêta |
| **Ollama** (Docker) | 🔜 Objectif 2 | Isoler l'environnement Ollama en conteneur |
| **claw-code** | 🔜 Objectif 2 | Agent CLI open-source (réécriture Rust de Claude Code leaké) — supporte Ollama + skills locaux |
| `build-your-own-x` | 🔜 À consulter | Construire RAG, agent, LLM from scratch — ressource formation |

```bash
# Maintenant
pip install manim airllm

# Flowise (fin Objectif 1 — Second Cerveau visuel)
npx flowise start   # interface web : http://localhost:3000

# Objectif 2
# n8n    → docker run -p 5678:5678 n8nio/n8n
# claw-code → git clone https://github.com/ultraworkers/claw-code
```

> **Priorité low-code :** Flowise d'abord (Second Cerveau) → n8n ensuite (automatisation complète) → Activepieces (notifications légères).

---

#### 6. Formation

| Ressource | Statut | Usage |
|---|---|---|
| **roadmap.sh** | 🔜 À consulter | Roadmaps Python, IA, agents — structurer l'apprentissage |
| **build-your-own-x** | 🔜 À consulter | Implémenter RAG, agent, LLM from scratch |
| **Anthropic Skilljar** | 🔜 Prioritaire Obj 2 | Claude Code 101 → MCP → Subagents → Agent Skills |

---

#### Récapitulatif — installer maintenant vs plus tard

```
── Maintenant (Objectif 1) ──────────────────────────────────────
pip install manim airllm llama-index chromadb sentence-transformers
ollama pull deepseek-math:7b
ollama pull phi3:mini
Connecter MCP Context7 dans Claude
npx flowise start   ← Second Cerveau visuel

── Fin Objectif 1 ───────────────────────────────────────────────
Ingérer wiki + PDFs + YouTube dans ChromaDB via LlamaIndex
Requêtes RAG depuis brain_query.py

── Objectif 2 (agent autonome) ──────────────────────────────────
pip install langchain llmfit
Installer LM Studio       → https://lmstudio.ai
Installer Docker          → Ollama container + n8n + Activepieces
git clone claw-code       → https://github.com/ultraworkers/claw-code
Cours Anthropic Skilljar  → Claude Code 101 → MCP → Subagents
```

---

## 🌿 Architecture des branches Git

| Branche | Rôle | Tracking |
|---|---|---|
| `Riemann_Lab_IA` ⭐ | Développement principal — Python, wiki, docs, benchmarks | `origin/Riemann_Lab_IA` |
| `Riemann_Lab_C` | Phase C — module C, libmpfr, Illinois accéléré, ASM | `origin/Riemann_Lab_C` |
| `Riemann_Lab_Test` | Tests ponctuels, Codespaces, expérimentations | `origin/Riemann_Lab_Test` |
| `main` | Production stable — merge depuis `Riemann_Lab_IA` | `origin/main` |

> **Convention :** toutes les branches de travail suivent le préfixe `Riemann_Lab_*`.  
> `phase-C-core` supprimée le 18 mai 2026 → renommée `Riemann_Lab_C`.

### Changer de branche

```bash
git checkout Riemann_Lab_IA   # Python, wiki, docs
git checkout Riemann_Lab_C    # Module C, libmpfr, Illinois C
git checkout Riemann_Lab_Test # Tests ponctuels
```

---

## 📐 Règles KaTeX (rappel critique)

| ❌ Interdit | ✅ Correct |
|---|---|
| `\operatorname{Re}` | `\text{Re}` |
| `\operatorname{Im}` | `\text{Im}` |
| `\operatorname{...}` | `\text{...}` |

Délimiteurs : `$...$` inline, `$$...$$` display — dans `index.html` ET le wiki GitHub.

---

## 🔗 Références

| Ressource | Lien |
|---|---|
| Site du projet | https://hprzeta.github.io/Riemann_Lab/ |
| Code source | https://github.com/hprzeta/Riemann_Lab/tree/Riemann_Lab_IA/src |
| Rapport PDF v2→v3 | `pdf/optimisation/analyse_problemes_v2_v3_phase0.pdf` |
| LMFDB (tables de référence) | https://lmfdb.org/zeros/zeta/ |
| Odlyzko & Schönhage 1988 | https://doi.org/10.1090/S0002-9947-1988-0936813-0 |
| Turing 1953 | https://doi.org/10.1112/plms/s3-3.1.99 |
| Titchmarsh — Theory of ζ (§4.12) | https://archive.org/details/theoryofriemann00titc |

---

## 🚀 Prochaine session — reprendre ici

> **État au 19 mai 2026 :**  
> Stack Ollama : 3 modèles installés sur `/mnt/data` (mathstral, deepseek-coder, qwen3:4b).  
> `.bashrc` validé : `OLLAMA_MODELS` + `OLLAMA_CUDA=1` + tous les alias `zeta-*`.  
> Branches Git : convention `Riemann_Lab_*` en place — `phase-C-core` → `Riemann_Lab_C`.  
> Second Cerveau IA : architecture définie, stack complète documentée.  
> Low-code : Flowise (Second Cerveau) + n8n + Activepieces + claw-code ajoutés.  
> handoff.md déposé dans le wiki (`Riemann_Lab.wiki/`) — branche `master`.

**Reprendre avec :**
1. `ollama pull deepseek-math:7b` + `ollama pull phi3:mini` — compléter la stack LLM
2. Vérifier le run `compute_zeros_v3` T=10 000 (CSV + log + Turing)
3. Démarrer le Second Cerveau Phase 1 : `pip install llama-index chromadb sentence-transformers`
4. Lancer Flowise : `npx flowise start` — connecter Ollama + ChromaDB visuellement
5. Connecter MCP Context7 dans Claude
6. Fix lien PDF cassé dans le wiki + `git push origin master`

<!-- Mettre à jour cette section avant de fermer Claude -->

---
*Dernière mise à jour : 22 mai 2026 — 440 lignes*
