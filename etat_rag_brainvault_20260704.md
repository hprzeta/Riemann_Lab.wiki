> **Fichier :** etat_rag_brainvault_20260704.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-07-05

> 📌 **Note du 11/11/2026** — ce bilan est un état daté (juillet 2026), conservé tel quel. La collection a depuis été **réingérée le 04/10/2026 : 1258 passages** (838 à l'ingestion initiale du 05/07). État courant : [[Guide-RAG-BrainVault-Debutant]] et `STACK.md`.

# Bilan RAG / BrainVault — état des lieux avant Objectif 2

> Rapport de lecture seule. Aucun commit, aucune modification effectuée pendant cette
> investigation. À valider avant toute action (Étape 1 du plan, §5).

---

## 1. Stockage

| Élément | Constat | Verdict |
|---|---|---|
| `/etc/fstab` | `UUID=9476fad5-8512-4e0d-8cd4-50c9acae01c2  /mnt/vault_rag  ext4  defaults,noatime,nofail  0  2` — **ligne en double** (deux entrées pour le même UUID, la 2ᵉ sans `noatime`) | ⚠️ à nettoyer (garder une seule ligne, avec `noatime`) |
| `/mnt/vault_rag` | Monté, mais **vide** — aucun sous-dossier `corpus/`, `chromadb/`, `llamaindex_cache/`, `agent_logs/` | ⚠️ Écart avec la mémoire du 22/06 (structure créée puis probablement effacée, ou jamais persistée hors session) — **à recréer** |
| `/mnt/data` | 651 Go, 28 Go utilisés (5 %) — `datasets/`, `exports/`, `rapports/`, `monitoring/`, `models_ia/`, `swapfile` (17 Go), `logs/` | ✅ conforme au plan chaud/froid |
| `df -h` | `/` : 73 Go, 55 % utilisé (32 Go dispo) · `/mnt/data` : 590 Go dispo | ✅ marge confortable |

**Plan d'usage à graver (validé, à appliquer à l'Étape 1) :**

- **`/mnt/vault_rag` (SSD, chaud)** : `corpus/` (docs sources RAG), `chromadb/` (base vectorielle), `llamaindex_cache/` (index), `agent_logs/`. Convention : `VAULT_RAG=/mnt/vault_rag` dans tous les scripts Objectif 2.
- **`/mnt/data` (froid)** : `models_ia/ollama` (ne pas migrer), `datasets/` (dont CSV T=5M, à déplacer du repo avec lien symbolique si besoin), `exports/vault_backup/` (rsync périodique du SSD), `rapports/`, `swapfile`.
- **Sauvegarde** : `rsync -av /mnt/vault_rag/ /mnt/data/exports/vault_backup/` — ligne cron proposée ci-dessous, **non installée** :
  ```
  0 3 * * * rsync -av --delete /mnt/vault_rag/ /mnt/data/exports/vault_backup/ >> /mnt/data/logs/vault_backup.log 2>&1
  ```
  À intégrer ensuite au cron nocturne PC1→PC3→Proton Drive existant (sur confirmation).

---

## 2. Inventaire logiciel

| Composant | État | Détail / commande d'installation |
|---|---|---|
| **ChromaDB** | ✅ installé | `chromadb 1.5.9` |
| **LangChain** (+ community, core, text-splitters) | ✅ installé | `langchain 1.3.1`, `langchain-community 0.4.1`, `langchain-core 1.4.0` |
| **sentence-transformers** | ✅ installé | `5.3.0` |
| **LlamaIndex** | ❌ manquant | `pip install llama-index llama-index-vector-stores-chroma llama-index-embeddings-huggingface` (dans `zeta_env`, non exécuté) |
| **Ollama** | ✅ installé et actif | binaire `/usr/local/bin/ollama` |
| — modèle `mathstral:latest` | ✅ présent | 4.1 GB |
| — modèle `deepseek-coder:6.7b` | ✅ présent | 3.8 GB |
| — modèle `qwen3:4b` | ✅ présent | 2.5 GB |
| — modèle `phi3:mini` | ✅ présent (non demandé initialement) | 2.2 GB |
| **Docker** | ❌ absent du système | `sudo apt install docker.io` (ou `docker-ce`) si Flowise/n8n conteneurisés sont retenus |
| **Node/npm** | ✅ installé | `/usr/bin/node`, `/usr/bin/npm` — permet d'installer Flowise/n8n sans Docker |
| **Flowise** | ❌ manquant | `npm install -g flowise` puis `npx flowise start` (alternative sans Docker) |
| **n8n** | ❌ manquant | `npm install -g n8n` puis `n8n start` (alternative sans Docker) |

**Verdict :** socle Python RAG (ChromaDB + LangChain + sentence-transformers) prêt à 75 % — il manque **LlamaIndex**, nommé explicitement dans l'architecture cible du projet. Ollama + 3/3 modèles demandés sont opérationnels. Flowise/n8n ne sont pas encore nécessaires à l'Étape 1-4 (ils interviennent plus tard pour l'orchestration/publication) — à différer.

---

## 3. Inventaire documentaire (corpus)

### 3.1 Manifeste `scripts/inbox_ia_liens.md`

- **Dernière MAJ : 2026-06-11** (confirmé par `git log`)
- **34 documents** listés, répartis en 8 catégories (analyses techniques, maths/algorithmes, plans, sessions, guides, pavés pave1/pave2/pave3, Objectif 2)

### 3.2 Comparaison manifeste ↔ branche `inbox-ia` réelle

Les 34 fichiers du manifeste sont bien tous présents sur la branche `inbox-ia` (`git ls-files` confirmé) — **le manifeste est fidèle à son contenu**, mais **tous les fichiers qu'il référence sont figés au 2026-06-11** (ou plus tôt) :

| Fichier (sur inbox-ia) | Date du dernier commit inbox-ia | Date wiki actuelle | Écart |
|---|---|---|---|
| `Formules_zeta.md` | 2026-06-11 | 2026-07-04 (§30 ajouté) | **stale — §22 à §30 manquants** |
| `Bibliotheques.md` | 2026-06-11 | 2026-07-04 (§17 ajouté) | **stale — §17 manquant** |
| `STACK.md` | 2026-06-11 | 2026-07-04 | **stale** |
| `Bonnes-Pratiques-Claude-Code.md` | 2026-06-11 | 2026-06-23 | stale (léger) |
| `Guide-Git-GitHub.md` | 2026-06-11 | 2026-06-23 | stale (léger) |
| `Handoff.md` | 2026-06-03 | volatil | **exclu par règle d'ingestion — ne pas retoucher** |
| `README.md` | 2026-06-03 | — | stale, priorité basse |
| `maths_v7_ntermes_adaptatif.md`, `plan_v6_riemann.md` | 2026-06-11 | inchangés | à jour |

### 3.3 Ce qui manque intégralement à `inbox-ia` (jamais poussé)

**A — JOURNAL.md (critique)** : le fichier append-only n'a **jamais été poussé** sur `inbox-ia`. Toutes les entrées juin-juillet (T=500k, T=5M, v14, v15, Obj2) sont absentes du corpus RAG.

**B — Analyses vN→vN+1 manquantes** (présentes sur le wiki, absentes d'inbox-ia) :
- `analyse_problemes_v6_v7.md`, `analyse_problemes_v7_v8.md`, `analyse_problemes_v8_v9.md`, `analyse_problemes_v9_v10.md`, `analyse_problemes_v10_v12.md`, `analyse_problemes_v13_v15.md` (+ PDF `pdf/optimisation/analyse_problemes_v13_v15.pdf`)
- `analyse_problemes_v5_v4_1_20260602.md`, `analyse_run_T100000_v4_1.md`

**C — Architecture / guides manquants** :
- `Architecture-Cluster-Zeta.md` (IPs corrigées .94→.52)
- `Guide-Linux-Commandes.md` (§18 WireGuard maison/déplacement)
- `Diagnostic-WireGuard-Hotspot.md` (résolution confirmée 05/07)
- `Etape-1-Calcul-des-zéros-non-triviaux.md` (pavés v13/v14/v15)
- `ORGANISATION_FICHIERS.md`, `Roadmap.md`, `Structure-Projet-Complet.md`, `Arbre_dossiers_projet.md`
- `Configuration-Materielle-Logicielle.md`, `Plancher-Hardware-Architecture.md`
- `Phase-C-compute_zeros_v4.md`, `Phase-Optimisation-compute_zeros_v3.md`
- `Optimisation-Pourquoi-le-calcul-va-vite.md`, `MAINTENANCE_2026-06-23.md`
- `Guide-VSCode-Bonnes-Pratiques.md`, `Guide-Capture-Session-Claude-Code.md`
- `Archive-Fichiers-Obsoletes.md`, `Prompts-Claude-Code.md`

**D — Récaps / sessions / validations** :
- `session_20260606.md`, `Rapport-Session-27-06-2026.md`, `Rapport_validation_T10000.md`, `Interprétation-des-résultats-de-tests.md`

**E — Pédagogie (niveau-0 à niveau-5, séries, analyse complexe)** — non couverte par le manifeste actuel :
- `niveau-0-prerequis.md` → `niveau-5-expert.md`, `Partie-1-La-Théorie-Étape_1.md`, `Katex-cheatsheet.md`, `Tableau-Symboles-Mathématiques.md`, `Parcours-complet.md`, `Home.md`, `Methode.md`, `Projet-Zêta.md`, `Commandes-Wiki-Archive.md`

**F — `knowledge_base_obj2.md`** : existe (dernière MAJ **2026-06-01**, avant démarrage effectif de l'Objectif 2 le 04/07). Décrit encore « Obj. 2 (futur) » — **à mettre à jour** avant ingestion, pas seulement à pousser tel quel.

### 3.4 Modifications des sessions du 04/07/2026 — rien n'est sur inbox-ia

Confirmé par `git log --since="2026-07-04" --name-only --oneline` sur les deux dépôts :

**Wiki (déjà listé en B/C ci-dessus)** : `JOURNAL.md`, `Formules_zeta.md` (§30), `Bibliotheques.md` (§17), `STACK.md`, `analyse_problemes_v13_v15.md`, `Architecture-Cluster-Zeta.md`, `Etape-1-Calcul-des-zéros-non-triviaux.md`, `Guide-Linux-Commandes.md` (§18), `Diagnostic-WireGuard-Hotspot.md`.

**Repo `Riemann_Lab_C`** (code, pas de version markdown sur inbox-ia à ce jour) :
`illinois_arb.c/.so`, `scan_arb.c/.so`, `compute_zeros_v14.py`, `compute_zeros_v15.py`, `.claude/skills/riemann-lab/SKILL.md`, `skills_export/{phase-c-illinois,riemann-lab}/`, `docs/index.html`, `src/ia/prompts/PROMPT_CLAUDE_CODE_v15_session_20260704.md` (+ 2 prompts avec bandeau ARCHIVE), `scripts/backup_cluster_map.sh`, `README.md`, `scripts/wg_auto.sh`, `scripts/zeta_tmux.sh`.

⚠️ **Point ouvert** : `inbox-ia` ne contient aujourd'hui **que du Markdown**, aucun fichier `.py`/`.c`. L'architecture cible (§4) prévoit d'ingérer aussi `src/` — à trancher à l'Étape 1 : soit on pousse une copie markdown-wrappée du code sur `inbox-ia`, soit LlamaIndex indexe `src/` **directement depuis le repo `Riemann_Lab_C`** sans passer par `inbox-ia` (plus simple, évite de dupliquer le code sur une branche publique). **Avant toute décision : passer les fichiers `.c`/`.py`/scripts concernés au crible du skill `riemann-security-review`** (pas de secret, pas de chemin sensible) — non fait dans cette investigation.

### 3.5 Règle d'ingestion (rappel, gravée)

- **Sources de vérité** : pages wiki courantes, analyses vN→vN+1, code `src/` actuel → ingérées telles quelles.
- **Archives datées** (prompts anciens, récaps) : ingérées **uniquement** si bandeau `ARCHIVE` présent → traitées comme contexte historique.
- **JOURNAL.md** : ingéré tel quel (append-only daté).
- **Exclu** : `Handoff.md` (volatil), logs bruts, tout fichier sans en-tête daté.
- Rappel `ORGANISATION_FICHIERS.md` §5 : `inbox-ia` est une **branche de staging** (dépôt → lecture Claude → archive locale datée → `git rm`), pas un miroir permanent — à vider après ingestion complète.

---

## 4. Architecture cible

```
inbox-ia (raw GitHub, staging)  ─┐
wiki (master, pages courantes)  ─┼─→ LlamaIndex (chunking + embeddings)
src/ (code actuel, Riemann_Lab_C)─┤        │
PDFs (Titchmarsh, Odlyzko — absents localement, à obtenir si besoin) ─┘        │
                                                                     sentence-transformers
                                                                              │
                                                                              ▼
                                                                    ChromaDB ($VAULT_RAG/chromadb)
                                                                              │
                                                                              ▼
                                                              Ollama (mathstral) — requêtes RAG
                                                                              │
                                                                              ▼
                                                        Agent autonome : publie sur
                                                    hprzeta.github.io/Riemann_Lab/,
                                                génère rapports versionnés, route vers
                                                          hprzeta@protonmail.com
```

Objectif 2 : clarifier des idées, structurer des démonstrations, étudier les approches
récentes de l'HR et leurs blocages — pas de calcul numérique dans cette brique.

**Note PDFs** : aucun PDF Titchmarsh/Odlyzko trouvé localement — ce sont des références
bibliographiques (liens `STACK.md`), pas des fichiers possédés. Ingestion full-text
possible seulement si les PDF sont fournis/achetés — sinon garder les liens LMFDB/Titchmarsh
comme métadonnées de citation, pas comme corpus.

---

## 5. Plan d'action ordonné

1. **Manifeste + push inbox-ia** : mettre à jour `scripts/inbox_ia_liens.md` (34 → ~60+ entrées) et pousser sur `inbox-ia` tous les documents listés en §3.3 (A à F) + rafraîchir les 3 fichiers stale (`Formules_zeta.md`, `Bibliotheques.md`, `STACK.md`). Trancher le point ouvert §3.4 (code sur inbox-ia ou indexation directe de `src/`) et passer tout export de code par `riemann-security-review` avant push.
2. **Installer la stack manquante** : `pip install llama-index ...` dans `zeta_env`, créer `/mnt/vault_rag/{corpus,chromadb,llamaindex_cache,agent_logs}`, corriger la ligne dupliquée dans `/etc/fstab`, test ChromaDB hello-world sur le SSD.
3. **Première ingestion complète** du corpus (règle §3.5) dans ChromaDB via LlamaIndex.
4. **Premier test requête** : *« Quel est le seuil SEUIL_1NEWTON et pourquoi ? »* — validation croisée avec `Formules_zeta.md` §30.
5. **Parcours Skilljar** : Building with Claude API → MCP → Subagents → Agent Skills.

---

## Points d'attention avant validation

- Ligne `fstab` dupliquée pour `vault_rag` (§1).
- `/mnt/vault_rag` vide — écart avec la mémoire du 22/06, structure à recréer.
- LlamaIndex absent alors que central à l'architecture cible.
- `knowledge_base_obj2.md` à mettre à jour (encore « Obj. 2 futur ») avant de l'ingérer.
- Code sur `inbox-ia` (branche publique) : vérification sécurité obligatoire avant tout push (§3.4).

---
*etat_rag_brainvault_20260704.md · wiki racine · branche master · hprzeta · MAJ 2026-07-05 · 178 lignes (compteur corrigé le 8 décembre 2026)*
