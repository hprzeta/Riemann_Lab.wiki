# Riemann_Lab — Handoff
> Dernière mise à jour : 23 mai 2026 — hprzeta  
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

### Hiérarchie CLAUDE.md — correction requise (24 mai 2026)

Claude Code lit les CLAUDE.md en cascade mais **ne suit pas les sous-dossiers automatiquement**.
`~/projet_zeta/CLAUDE.md` (②) ne pointe pas encore vers ③ et ④.

**À ajouter en bas de `~/projet_zeta/CLAUDE.md` :**
```markdown
## Fichiers de contexte complémentaires

### Phase C — lire aussi
- `src/calculs/optimisation/CLAUDE.md` — règles Illinois, ctypes, précision adaptative
- `src/calculs/optimisation/c_modules/CLAUDE.md` — PREC=170, libmpfr, Makefile

### Bases de référence
- `/home/riemann/.claude/skills/zeta-lab/references/Formules_zeta.md`
- `/home/riemann/.claude/skills/zeta-lab/references/Bibliotheques.md`

### Skills actifs
- `/home/riemann/.claude/skills/zeta-lab/SKILL.md`
- `/home/riemann/.claude/skills/zeta-lab/SKILL_phase_c.md`
```

**Ordre de lecture complet (cascade) :**
```
① ~/.claude/CLAUDE.md                              ← global léger
② ~/projet_zeta/CLAUDE.md                          ← projet + liens vers ③④
③ src/calculs/optimisation/CLAUDE.md               ← Phase C local
④ src/calculs/optimisation/c_modules/CLAUDE.md     ← module C
```

**Skills — déclenchement à la demande (pas en cascade) :**
```
~/.claude/skills/code-review/         → "audite ce code"
~/.claude/skills/security-review/     → "risque segfault"
~/.claude/skills/zeta-lab/SKILL.md    → "zéro de zeta", "Z(t)"
~/.claude/skills/zeta-lab/SKILL_phase_c.md → "illinois_mpfr", "Phase C"
references/Formules_zeta.md           → formules de référence
references/Bibliotheques.md           → stack Python/C
```

> ⚠️ **Erreur corrigée :** le `CLAUDE.md` projet complet (208 lignes, contexte Riemann) avait été
> copié par erreur dans `~/.claude/CLAUDE.md` (global), écrasant les instructions générales.
> Deux fichiers distincts ont été recréés. Le fichier global s'appelait `CLAUDE_global_dot-claude.md`
> et devait être renommé en `CLAUDE.md` — Claude Code ne reconnaît **que** ce nom exact.

**Hiérarchie correcte — Claude Code lit en cascade :**

```
~/.claude/CLAUDE.md                                          ← 🌍 GLOBAL (26 lignes — léger)
~/projet_zeta/CLAUDE.md                                      ← ⭐ PROJET (208 lignes — Riemann complet)
~/projet_zeta/src/calculs/optimisation/CLAUDE.md             ← 🔧 LOCAL Phase C
~/projet_zeta/src/calculs/optimisation/c_modules/CLAUDE.md   ← 🔩 MODULE C
```

| Fichier | Contenu | Lignes | Statut |
|---|---|---|---|
| `~/.claude/CLAUDE.md` | Langue FR, style, règles légères — tous projets | 26 | ✅ en place |
| `~/projet_zeta/CLAUDE.md` | Contexte Riemann complet — formules, stack, GPU, Git | 208 | ✅ commité sur `Riemann_Lab_IA` |
| `src/calculs/optimisation/CLAUDE.md` | Phase C — Illinois, ctypes, précision adaptative | 108 | ✅ en place |
| `src/calculs/optimisation/c_modules/CLAUDE.md` | Règles C — libmpfr, PREC=170, mémoire, Makefile | 97 | ✅ en place |

**Lancer Claude Code depuis VS Code (méthode recommandée Phase C) :**
```bash
cd ~/projet_zeta/
source zeta_env/bin/activate
git checkout Riemann_Lab_C
# Ctrl+` pour ouvrir terminal intégré VS Code, puis :
claude
```

**Contenu `~/.claude/` vérifié (screenshot 23 mai 2026) :**
```
~/.claude/
├── CLAUDE.md              ← ✅ global léger (renommé depuis CLAUDE_global_dot-claude.md)
├── history.jsonl
├── MEMORY.md
├── skills/
│   ├── code-review/
│   │   └── SKILL.md       ← ✅ installé 23 mai
│   ├── security-review/
│   │   └── SKILL.md       ← ✅ installé 23 mai
│   └── zeta-lab/
│       ├── SKILL.md
│       ├── SKILL_phase_c.md
│       └── references/
└── projects/
    └── -home-r...ojet-zeta/memory/skills/zeta-lab/
```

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
- [x] Architecture C définie et documentée dans `SKILL_phase_c.md`
- [x] `CLAUDE.md` locaux générés (23 mai 2026)
- [x] Prompt de démarrage Claude Code rédigé : `PROMPT_CLAUDE_CODE_PHASE_C.md`
- [x] **Session nuit 23→24 mai** — fichiers C créés par Claude Code :
  - `z_function.h` + `z_function.c` — θ(t) Stirling + Z(t) RS en double
  - `illinois_mpfr.h` + `illinois_mpfr.c` — Illinois 170 bits libmpfr (170 lignes)
  - `Makefile` — compile → `illinois_mpfr.so` ✅ zéro warning
  - `test_illinois.py` — validation 10 zéros LMFDB
- [x] Compilation `make` → `illinois_mpfr.so` ✅ gcc 13.3.0, libmpfr 4.2.1
- [x] **Bug identifié** : `Z_mpfr` et `Z_double` non cohérentes → écart ~0.3 au lieu de 1e-10
- [x] **Solution choisie — Option B** :
  - Détection : `mpmath.siegelz` (Python) → intervalles garantis
  - Affinage : `illinois_mpfr` C → précision 170 bits
  - Validation : `Z_mpfr_eval` (cohérence interne)
- [x] `illinois_mpfr.h` modifié — ajout `Z_mpfr_eval`
- [ ] **🔴 REPRENDRE ICI** : modifier `test_illinois.py` avec `mpmath.siegelz` → test ≥ 9/10
- [ ] Benchmark Illinois C vs mpmath sur 100 zéros → gain attendu ×5–10
- [ ] Intégrer dans `compute_zeros_v4.py` avec fallback automatique
- [ ] Phase Arb → `python-flint`, version partielle Odlyzko-Schönhage
- [ ] Rapport de transition v3→v4 (format `.md` + PDF LaTeX)

**Monitoring tokens installé (23 mai 2026) :**
```bash
pip install claude-statusbar --break-system-packages && cs --setup
# Barre en bas : 5h|79%|⏰59m | 7d|16%| Sonnet 4.6(148k/200k)
```
⚠️ Quand `5h > 80%` → taper `/btw Stop — résume` pour sauver le contexte avant coupure.

**Prompt de reprise Phase C (après reset session) :**
```
Phase C — Reprends le travail.
Fichiers créés : illinois_mpfr.c/h, z_function.c/h, Makefile, test_illinois.py.
Compilation OK (zéro warning). Bug Z_mpfr/Z_double résolu par Option B.
Solution : détection mpmath.siegelz + affinage illinois_mpfr C 170 bits.
REPRENDRE : modifier test_illinois.py avec mpmath.siegelz → test ≥ 9/10.
Travaille de façon visible — montre chaque fichier modifié.
```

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
| `phase-c-illinois` | ✅ en place | Skill dédié Phase C — libmpfr, Illinois C, ctypes, benchmarks |
| `code-review` | ✅ **installé 23 mai** | `~/.claude/skills/code-review/SKILL.md` |
| `security-review` | ✅ **installé 23 mai** | `~/.claude/skills/security-review/SKILL.md` |
| `skills.sh` | 🔜 À explorer | `npx antigravity-awesome-skills` — npm requis (installé) |
| `mattpocock/skills` | 🔜 **Objectif 2 uniquement** | Voir note ci-dessous |

**Note `mattpocock/skills` (23 mai 2026) :**
Repo très populaire (~77 000 ⭐, #1 GitHub Trending), publié par Matt Pocock (éducateur TypeScript).
Il publie son `.claude/skills/` personnel comme référence communautaire.
Skills les plus utiles du repo :

| Skill mattpocock | Usage dans Riemann_Lab | Quand |
|---|---|---|
| `/grill-with-docs` | Aligne Claude Code sur le contexte avant de coder — crée un `CONTEXT.md` projet | Début de chaque session Phase C/agent |
| `/diagnose` | Débogage structuré — très utile pour segfaults `illinois_mpfr.c` | Quand le C plante |
| `/caveman` | Réduit la verbosité de l'agent à zéro quand on sait ce qu'on veut | Phase C avancée |
| `/write-a-skill` | Crée de nouveaux skills avec structure progressive | Fabrication skills agent Obj. 2 |

**Verdict :** généraliste TypeScript/web — les skills Riemann_Lab maison (`SKILL.md`, `SKILL_phase_c.md`) sont plus adaptés pour la Phase C. Installer mattpocock/skills pour l'Objectif 2 (agent autonome).

```bash
# Installation (Objectif 2 — pas maintenant)
npx mattpocock/skills install
```

---

#### 3. MCP (Model Context Protocol)

| Outil | Statut | Rôle |
|---|---|---|
| **MCP GitHub** | ✅ **connecté 23 mai — 26 tools** | Lire/écrire dans `hprzeta/Riemann_Lab` |
| **Context7** | 🔜 À connecter | Injecte la doc à jour (mpmath, numpy, libmpfr) dans Claude |
| **MCP Proton Drive** | 🔜 Prochaine session | Dépôt rapports v4 (nécessite app desktop Proton) |
| **MCP Proton Mail** | 🔜 Objectif 2 | Envoi automatique rapports à `hprzeta@protonmail.com` |

**Configuration MCP GitHub — histoire complète (23 mai 2026) :**

Trois tentatives avant de trouver la bonne méthode :

1. `--transport http https://api.githubcopilot.com/mcp/` → **ÉCHEC** — nécessite GitHub Copilot payant, pas juste un PAT
2. `claude mcp add-json` avec Bearer dans `~/.claude.json` → **ÉCHEC** — token tronqué lors du copier-coller terminal
3. `@modelcontextprotocol/server-github` via npx + `.mcp.json` projet → **✅ SUCCÈS — 26 tools**

**Config finale dans `~/projet_zeta/.mcp.json` :**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "TON_TOKEN"
      }
    }
  }
}
```

**Tokens GitHub — état final (23 mai 2026) :**

| Nom | Type | Expiration | Utilité | Action |
|---|---|---|---|---|
| `claude-code-mcp-github` | Fine-grained PAT | 21 août 2026 | MCP GitHub — 26 tools | ✅ **garder** |
| `git-push-riemann` | Classic PAT — repo | mai 2027 | git push/pull | 🗑️ **supprimer** — SSH suffit |
| `zeta-lab-riemann` | Classic PAT — admin | jamais | git push/pull (ancien) | 🗑️ **supprimer** — trop permissif + SSH suffit |

**Pourquoi SSH remplace les tokens classic :**

| Méthode | Fonctionnement | Sécurité |
|---|---|---|
| Token HTTPS | `https://hprzeta:TOKEN@github.com/...` | Token visible dans config |
| **SSH** ✅ | Clé privée `~/.ssh/id_ed25519` | Jamais de token en clair |

**Remote Git configuré en SSH (23 mai 2026) :**
```bash
git remote set-url origin git@github.com:hprzeta/Riemann_Lab.git
git push origin Riemann_Lab_C
# → Everything up-to-date  (sans mot de passe) ✅
```

**Seul token à conserver :** `claude-code-mcp-github` (fine-grained, MCP uniquement, read-only).
**À supprimer :** `git-push-riemann` + `zeta-lab-riemann` sur `github.com/settings/tokens`.

---

**PAT vs Deploy Key vs SSH — différences expliquées :**

| Type | Usage | Pour MCP GitHub |
|---|---|---|
| **PAT fine-grained** | Token personnel, permissions précises par repo | ✅ **C'est ça qu'on utilise** |
| **PAT classic** | Token personnel, permissions larges (tous repos) | ⚠️ Fonctionne mais trop permissif |
| **Deploy Key** | Clé SSH liée à UN repo — pour CI/CD automatisé | ❌ Pas pour MCP |
| **SSH key** | Authentification Git en ligne de commande | ❌ Pas pour MCP — pour `git push/pull` |

**Règle simple :**
- `git push / git pull` → SSH key (déjà configurée si tu pousses sans mot de passe)
- MCP GitHub / API GitHub → PAT fine-grained
- GitHub Actions / CI → Deploy Key ou PAT dans les secrets

**Leçon clé :** `api.githubcopilot.com/mcp` = endpoint Copilot Enterprise, pas pour PAT simple.
Toujours utiliser `@modelcontextprotocol/server-github` pour un usage PAT standard.

```bash
# Vérifier la connexion dans Claude Code
/mcp
# Doit afficher : github · ✓ connected · 26 tools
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
── Phase C (maintenant) ─────────────────────────────────────────
sudo apt install libmpfr-dev libgmp-dev gcc build-essential
Connecter MCP Context7 dans Claude Code  ← doc libmpfr 4.x live
Activer skill code-review + security-review dans Claude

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
npx mattpocock/skills install  ← skills communautaires agent
```

**Analyse `IA_tools.txt` (23 mai 2026) — outils par priorité :**

| Colonne | Outil | Pertinence Phase C | Pertinence Obj. 2 |
|---|---|---|---|
| MCP | **Context7** | ⭐⭐⭐ doc libmpfr/gcc live | ⭐⭐ doc LangChain/MCP |
| Skills | `code-review` | ⭐⭐⭐ audit code C/ctypes | ⭐⭐ |
| Skills | `security-review` | ⭐⭐ vérif `.so` + interfaces | ⭐ |
| Skills | `mattpocock/skills` | ⭐ trop généraliste (TypeScript) | ⭐⭐⭐ |
| LLM | DeepSeek (en ligne) | ⭐⭐ raisonnement C alternatif | ⭐⭐⭐ |
| Tools | `canirun.ai` | ⭐ vérif python-flint sur GTX 960M | ⭐ |
| Tools | `airllm` | — | ⭐⭐ gros LLM en 8 GB RAM |
| Formation | `build-your-own-x` | ⭐⭐ internals MPFR from scratch | ⭐⭐ |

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

> **État au 24 mai 2026 — après session nuit 23→24 mai :**
> Phase C démarrée — 6 fichiers C créés, `illinois_mpfr.so` compilé zéro warning ✅
> Bug `Z_mpfr`/`Z_double` identifié, stratégie Option B choisie ✅
> Monitoring tokens `claude-statusbar` installé ✅
> Context7 installé via `/plugin install context7@claude-plugins-official` ✅
> SSH remote configuré — `git push` sans mot de passe ✅
> `CLAUDE.md` hiérarchie à corriger : ajouter liens Phase C + skills dans `~/projet_zeta/CLAUDE.md`

**Reprendre avec :**

1. Ouvrir VS Code → terminal intégré (`Ctrl+\``) :
   ```bash
   cd ~/projet_zeta/
   source zeta_env/bin/activate
   git checkout Riemann_Lab_C
   claude
   ```

2. Coller ce prompt de reprise Phase C :
   ```
   Phase C — Reprends le travail.
   Fichiers créés : illinois_mpfr.c/h, z_function.c/h, Makefile, test_illinois.py.
   Compilation OK (zéro warning). Bug Z_mpfr/Z_double résolu par Option B.
   Solution : détection mpmath.siegelz + affinage illinois_mpfr C 170 bits.
   REPRENDRE : modifier test_illinois.py avec mpmath.siegelz → test ≥ 9/10.
   Travaille de façon visible — montre chaque fichier modifié.
   ```

3. Corriger `~/projet_zeta/CLAUDE.md` — ajouter section liens (voir section "Hiérarchie CLAUDE.md")

4. Supprimer tokens inutiles sur `github.com/settings/tokens` :
   - `git-push-riemann` → Delete
   - `zeta-lab-riemann` → Delete

5. **Proton Drive MCP** (session séparée) :
   ```bash
   git clone https://github.com/anyrxo/proton-drive-mcp.git ~/tools/proton-drive-mcp
   cd ~/tools/proton-drive-mcp && npm install && npm run build
   ```

<!-- Mettre à jour cette section avant de fermer Claude -->

---
*Dernière mise à jour : 24 mai 2026 — 697 lignes*
