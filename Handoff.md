# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **19 juillet 2026** — rag_query.py créé, testé, durci (2 faux positifs corrigés) · chantier RAG (3 blocs) clos

---

## 📍 REPRENDRE ICI — Prochain jalon : Objectif 2 (suite)

### Prochaine action prioritaire

**Objectif 2 — étapes 1-4 FAITES** (RAG vault opérationnel, 838 chunks ingérés).
**19/07/2026 : boucle RAG industrialisée, testée, et durcie contre l'hallucination**
(voir section ci-dessous) — reste :
1. Anthropic Skilljar : Claude Code 101 → MCP intro/avancé → **Subagents → Agent Skills** (à faire)
2. ✅ ~~Décider quoi faire de l'hallucination mathstral~~ → tranché : la consigne de
   citation seule ne suffit PAS (mathstral cite une vraie source pour une valeur
   fausse), ajout d'une vérification programmatique (`valeurs_non_ancrees()`,
   commit `01934df`) qui compare les chiffres de la réponse au texte brut des
   chunks — signal fiable indépendant de ce que le modèle prétend citer.
3. ✅ ~~Industrialiser la boucle RAG~~ → `scripts/rag_query.py` (commits `86ab0ae`
   puis `01934df`, `Riemann_Lab_C`) — retrieval ChromaDB + génération mathstral en
   une commande, garde montage SSD, avertissement RAM, log optionnel, détection
   d'hallucination sur valeurs numériques/IP.
4. ✅ ~~Terminer le test RAG complet 2 questions~~ → fait, résultats ci-dessous.
5. **Limite connue à garder en tête :** `valeurs_non_ancrees()` ne détecte pas une
   valeur correcte mal **attribuée** (ex. la bonne IP `.52` collée à la mauvaise
   machine) — seulement une valeur totalement absente du contexte. Pas un problème
   bloquant aujourd'hui, mais à ne pas oublier si un test futur semble "propre"
   alors que l'attribution est fausse.

### 🐛 Piège RAG — retrieval marginal mais compensé par le contexte (confirmé 19/07/2026)

- **Bug d'affichage corrigé le 06/07** (`file_name`→`file`, commit `9445f62`) : ce n'était
  qu'un bug d'affichage dans `rag_monitor.py`, pas le vrai problème.
- **Le vrai problème persiste, maintenant quantifié :** pour la requête "Quel est le
  seuil SEUIL_1NEWTON ?", le bon chunk (`analyse_problemes_v13_v15.md`, distance 1.182)
  reste hors du top-6 (chunks génériques à 1.116-1.179 mieux classés). Cause probable :
  `all-MiniLM-L6-v2` (généraliste anglais) discrimine mal le jargon technique
  français+code sur ce corpus très mathématique — bruit de fond élevé (1.1-1.6 partout).
- **Mais la génération a quand même donné la bonne réponse (`20000.0`)** grâce à un
  chunk voisin pertinent (`illinois_arb.c`, distance 1.179, contient la définition
  C). Donc retrieval imparfait ≠ échec systématique — à re-tester avec `--k` plus
  grand ou un `chunk_size` réduit si on veut fiabiliser.

### 🆕 Piège RAG n°2 — hallucination mathstral malgré bon retrieval (découvert 19/07/2026)

Test de contrôle qualité prévu (`Guide-RAG-BrainVault-Debutant.md` §5) : « Quelles sont
les IP des 4 machines du cluster ? » → attendu `.24 / .52 / .22 / .54`.

- **Retrieval bon cette fois** (distances 0.994-1.122, nettement meilleures que Q1).
- **Génération avec 2 erreurs sur 4** : mathstral a répondu `.24 / .53 / .25 / .54` —
  PC2 et PC3 inventés (`.53` au lieu de `.52`, `.25` au lieu de `.22`). Pas le piège
  `.94` (archive obsolète) déjà documenté — un problème différent et nouveau.
- **Hypothèse :** les 4 IP ne sont pas regroupées dans un seul chunk retrouvé (le
  chunk #2 dit "Fiche technique des **3** machines" — la 4ᵉ IP vient d'un autre
  extrait), le modèle a pu "recomposer" en confondant des chiffres.
- **Leçon :** un bon retrieval ne garantit pas une génération fidèle sur des données
  factuelles précises (IP, seuils, constantes) — vérifier systématiquement contre la
  source avant de faire confiance à une réponse RAG chiffrée.

### 🔧 Mitigation testée et durcie (19/07/2026, suite)

1. **Tentative 1 — contraindre le prompt à citer la source exacte** : échec, pire
   que sans consigne. Retest de la question IP cluster avec prompt exigeant une
   citation `[fichier]` après chaque fait → mathstral a répondu `.50/.51/.52/.53`
   (séquence plausible mais **4 valeurs sur 4 fausses**, contre 2/4 sans la
   consigne) tout en citant correctement `Architecture-Cluster-Zeta.md` sur les 4
   lignes. **La citation donne une fausse impression de fiabilité sans réduire
   l'hallucination** — un modèle 7B local n'est pas fiable pour s'auto-vérifier.
2. **Tentative 2 — vérification programmatique** (`valeurs_non_ancrees()`,
   `scripts/rag_query.py`, commit `01934df`) : extrait les nombres/IP de la
   réponse et vérifie leur présence littérale dans le texte brut des chunks
   récupérés, indépendamment de toute citation déclarée par le modèle. **Testé et
   validé** : détecte 2/2 IP fausses sur la réponse sans consigne, 3/3 sur celle
   avec consigne (la 4ᵉ, `.52`, existe dans le contexte mais mal attribuée — non
   détectable par cette méthode, voir limite ci-dessus).
3. **Bug annexe corrigé au passage :** `citations_douteuses()` cherchait
   `[fichier]` strictement, mais mathstral a produit `([fichier])` (délimiteurs
   doublés) — regex simplifié pour chercher le nom de fichier directement, peu
   importe l'enrobage.

### ✅ Confirmation croisée sur SEUIL_1NEWTON (19/07/2026, suite) — 2 faux positifs trouvés et corrigés

Retest de la question déjà validée pour confirmer les garde-fous — a bien révélé 2 bugs
(commit `3307bad`, `Riemann_Lab_C`) :

1. `citations_douteuses()` comparait le nom de fichier extrait de la réponse au
   **chemin complet** stocké en métadonnée pour le code (`src/.../illinois_arb.c`)
   → faux positif "citation fabriquée" sur une source pourtant bien retrouvée.
   Fix : comparaison sur `os.path.basename` des deux côtés.
2. `valeurs_non_ancrees()` ne gérait pas les séparateurs de milliers — mathstral a
   répondu `20,000.0` pour la valeur correcte `20000.0` → faux positif. Fix :
   `normaliser_separateurs_milliers()` (virgule/espace suivi d'un chiffre) appliquée
   aux deux côtés avant comparaison.

Après correction, un 3ᵉ appel a produit `20.000 (double)` — le check l'a signalé
**à raison** : lu en notation française, `20.000` = 20 (pas 20 000), littéralement
absent de la source. **Le check fonctionne comme prévu** : il ne fait pas que
détecter des valeurs fausses, il détecte aussi un formatage ambigu qui mérite une
vérification humaine. Note en passant : mathstral change de format à chaque appel
pour la même valeur (`20000.0` → `20,000.0` → `20.000`) — instabilité de
formatage numérique à garder en tête au-delà du seul risque d'hallucination.

**Chantier RAG (3 blocs + mitigation hallucination) considéré clos pour cette
session.** Prochaine reprise : Anthropic Skilljar (point 1 ci-dessus), ou nouvelle
priorité à définir.

**Alternative :** run T=5M avec v15 pour investigation des 96 manquants (~18h estimé).

### ✅ Audit des 4 skills Claude Code (06/07/2026) — 2 désync réelles corrigées

Vérification systématique des skills du projet sur les 3 emplacements (global
`~/.claude/skills/`, repo tracké `.claude/skills/`, `skills_export/`) :

- **`riemann-lab`** — `SKILL.md` OK, mais `references/{Formules_zeta,Bibliotheques}.md`
  dans le repo tracké étaient **restés figés** au commit `8dc5908` (500/349 lignes)
  alors que `skills_export`/global avaient les mises à jour v14/v15 + KaTeX (969/428
  lignes). Cause : le commit `269aff5` n'avait synchronisé que `SKILL.md`, pas les
  références. **Corrigé** : copie depuis `skills_export` → commit `87ffa12`.
- **`phase-c-illinois`** — désync plus grave : **vraie divergence**, pas un simple
  retard. Depuis le 11/06, la copie repo avait continué avec le contenu v6/v7/v8
  (leçon précision SIMD) pendant que `skills_export`/global évoluaient séparément
  avec v9/v12-v15 (Brent, cache RS, SEUIL_1NEWTON) — chaque copie manquait le contenu
  de l'autre. **Corrigé** : fusion manuelle des deux lignées en un fichier
  chronologique complet v4.1→v15 (368 lignes) — commit `acefd4b`.
- **`riemann-code-review`** et **`riemann-security-review`** — ✅ RAS, identiques
  partout (global = repo, 123 lignes chacun), absents de `skills_export/` par design
  (jamais exportés là, pas une désync).

**Leçon retenue :** la « règle de double mise à jour » (voir `CLAUDE.md` racine) doit
couvrir explicitement `SKILL.md` **et** tous les fichiers `references/*.md` — un
commit qui ne touche que `SKILL.md` laisse les références dériver silencieusement.

Sync 4 branches (les 2 fix) : `Riemann_Lab_C` (`87ffa12` puis `acefd4b`) → `main`
(`6a151b0` puis `54e4f70`) · `Riemann_Lab_IA` (`c2741f1` puis `ba80b59`) ·
`Riemann_Lab_Test` (`0771117` puis `89dbff3`). Toutes à jour avec origin.

### ✅ Session RAG BrainVault (05/07/2026, suite) — outillage + guide + sync

- `scripts/rag_monitor.py` créé et testé (`--test-query`) : collection
  `riemann_lab_corpus` **838 chunks** confirmés, recherche HNSW **0.091 s** (< 1 s ✅),
  chargement modèle embedding 18.4 s. Garde montage SSD intégrée (leçon 05/07 : écriture
  silencieuse si `/mnt/vault_rag` non monté).
- `Guide-RAG-BrainVault-Debutant.md` (wiki racine) + `.pdf` (`pdf/optimisation/` sur
  `Riemann_Lab_IA` + copie ProtonDrive `cours/`) publiés — guide pédagogique pour reprise
  à froid du RAG.
- Sync 4 branches effectué : `Riemann_Lab_C` (`95381e5`) → `main` (`e3ae517`) ·
  `Riemann_Lab_IA` (`0305742`) · `Riemann_Lab_Test` (`7d7e866`). Toutes à jour avec origin.

### ✅ WireGuard hotspot — terminé (05/07/2026)

`wg_auto.sh` + dispatcher NetworkManager + sudoers installés (04/07/2026). Cause racine
du blocage tunnel trouvée et corrigée sur PC4 : `AllowedIPs` vide pour le peer PC1
(doublon `wgaip [WG_PC1]/32` sur le mauvais peer dans `/etc/hostname.wg0`). **Fix
confirmé le 05/07/2026** depuis un hotspot mobile (endpoint IPv6) : ping + SSH + accès
PC2/PC3 tous OK, 0% perte. Le blocage handshake IPv4 par ce forfait mobile reste
non résolu (contournement : endpoint IPv6). Détails → `Diagnostic-WireGuard-Hotspot.md`.

---

## ✅ État actuel (4 juillet 2026 — fin de session)

| Élément | État |
|---|---|
| Run T=5M (v13) | ✅ Terminé — 10 016 377 / 10 016 473 zéros · **96 manquants** |
| v13 | ✅ Commitée 4 branches · commit `a0e6e41` |
| v14 | ✅ Commitée 4 branches · commit `d4b3611` · 7.7 min T=100k |
| **v15** | ✅ **Commitée Riemann_Lab_C** · commit `adf5d2a` · **4.4 min** · Obj2 ✅ |
| BLOC 1 (wiki) | ✅ JOURNAL §04/07 · Formules_zeta §30 · Bibliotheques §17 · STACK v12→v15 |
| BLOC 2 (skills) | ✅ riemann-lab + phase-c-illinois mis à jour · skills_export/ commité |
| BLOC 3 (site) | ✅ docs/index.html v15 · ×28 600+ · 4.4 min · Obj2 ✅ |
| BLOC 4 (rapport) | ✅ analyse_problemes_v13_v15.md + PDF · wiki `2f845e4` · pdf `fda4fb9` |
| BLOC 5 (sync) | 🔄 en cours — sync 4 branches + Handoff |

---

## 📊 Tableau des versions — T=100k (PC1, 8 workers, turbo)

| Version | Temps | Vitesse | Turing | LMFDB | Commit | Algorithme clé |
|---|---|---|---|---|---|---|
| v12 | 8.8 min | 261 z/s | COMPLET ✅ | 20/20 | `f0e8430` | Illinois Z_rs_double + 2 Newton Arb |
| v13 | 8.50 min | 271 z/s | COMPLET ✅ | 20/20 | `77efd10` | T_SEUIL=65, TOL 1e-12 |
| v14 | 7.7 min | 299 z/s | COMPLET ✅ | 20/20 | `d4b3611` | + cache log_n/isqrt_n 33 KB |
| **v15** ⭐ | **4.4 min** | **517 z/s** | **COMPLET ✅** | **20/20** | `adf5d2a` | + SEUIL_1NEWTON=20k |

**Gain global v1 → v15 : ×28 600+** (21h → 4.4 min)

---

## 🧮 Invariants techniques v15

| Invariant | Valeur | Raison |
|---|---|---|
| `SEUIL_1NEWTON` | 20 000 | biais_RS(20k) ≈ 6.4e-7 → ε 1 Newton ≈ 4e-13 < tol |
| `N_MAX_CACHE` | 2100 | couvre T ≲ 27M, 33 KB, tient en L2 |
| Phase 2 t < 20k | 2 Newton | biais_RS grand → 1 Newton insuffisant (erreur ~1e-6) |
| Phase 2 t ≥ 20k | 1 Newton | économie 1 Z_arb · 87% des zéros T=100k |
| `tol` Illinois | 1e-12 | cohérent avec LMFDB 20/20 |
| Fallback mpmath | t < 65 | N_RS < 3 termes → Z_rs_double imprécis |

**Piège absolu :** 1 Newton fixe pour TOUT t → erreur ~1.75e-6 à t≈65 (LMFDB 14/20).
Toujours utiliser `int n_newton = (t_curr < SEUIL_1NEWTON) ? 2 : 1;`

---

## 🔍 96 zéros manquants T=5M — diagnostic définitif

| Indicateur | Valeur |
|---|---|
| Zéros attendus N(5M) | 10 016 473 |
| Zéros trouvés v13 | 10 016 377 |
| Manquants | **96** |
| 0 REJECT / 0 FALLBACK | ✅ confirmé par `ZETA_DEBUG_BRACKETS` |
| Cause | paires de zéros proches → pas de changement de signe visible sur grille Z_double |
| Illinois correct | oui — les brackets fournis sont tous bien affinés |

**Piste :** run v15 T=5M — économie ~18h (35h→~17h). Même STEP → manquants probablement identiques. Si réduction souhaitée : STEP/2 dans les segments déficitaires (rescan ciblé).

---

## ⚠️ Contraintes actives

- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant
- `STEP` adaptatif obligatoire — ne pas revenir à STEP fixe
- Turbo : toujours `zeta_turbo_on.sh` avant run long, `zeta_turbo_off.sh` après
- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas l'utiliser
- **Illinois Phase 2 : garder 2 Newton pour t < SEUIL_1NEWTON** — 1 Newton fixe → erreur 1e-6 pour t < 200
- `plt.savefig()` + `plt.close()` — jamais `plt.show()` en production
- PDF rapports → `pdf/optimisation/` sur Riemann_Lab_IA UNIQUEMENT
- SVG → `docs/images/` UNIQUEMENT ; jamais dans `scripts/` ni `docs/` racine

---

## 🖧 Cluster

| Hostname | IP | OS | Rôle |
|---|---|---|---|
| `zeta-lab` (PC1) | [IP_PC1] | Ubuntu · i7 4c | Calcul principal + orchestration |
| `zeta-calc-second` (PC2) | [IP_PC2] | Debian · Core2Duo | Calcul auxiliaire |
| `zeta-backup` (PC3) | [IP_PC3] | Ubuntu · Pentium | Backup rsync+rclone · auto |
| `zeta-secure` (PC4) | [IP_PC4] | OpenBSD 7.9 | Bastion WireGuard VPN |

---

## 📦 Commits de la session 04/07/2026

| Commit | Branche | Description |
|---|---|---|
| `d4b3611` | Riemann_Lab_C | feat(v14): cache log_n/isqrt_n — 7.7 min T=100k |
| `adf5d2a` | Riemann_Lab_C | feat(v15): SEUIL_1NEWTON=20k — 4.4 min · Obj2 ✅ |
| `a0864f1` | Riemann_Lab_C | chore(skills): export skills v14/v15 |
| `3f28651` | Riemann_Lab_C | feat(site): index.html v15 · ×28 600+ |
| `fda4fb9` | Riemann_Lab_C | docs(rapport): analyse_problemes_v13_v15 PDF |
| `613c426` | wiki/master | docs(wiki): BLOC 1 — JOURNAL/Formules/Biblio/STACK |
| `2f845e4` | wiki/master | docs(analyse): rapport v13→v15 MD |

---

*Handoff.md · **4 juillet 2026** · v15 active (4.4 min T=100k · ×1.93 vs v13 · LMFDB 20/20) · Objectif 2 démarré · ~100 lignes*
