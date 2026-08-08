# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **8 août 2026** — profiling réel `illinois_arb.so` (perf record) + comparaison
> Arb vs MPFR pur (Arb 11,9× plus rapide ET ~4 ordres de grandeur plus précis) ; piste
> multi-IA (DeepSeek/Claude/Kimi via API) explorée puis **abandonnée** (coût API non
> justifié) — `multi_ia_query.py` retiré. Chantier T=5M v15 (06/08) toujours en attente
> de décision, voir plus bas.

---

## 📍 REPRENDRE ICI — Profiling Phase C + abandon piste multi-IA (08/08/2026)

### Ce qui a été fait

- **`perf record` réel sur `illinois_refine_arb`** (300 brackets représentatifs, 2 zones
  t~[500,5000] 2-Newton / t~[50000,150000] 1-Newton, 85 232 échantillons @4000Hz) :
  **91% du temps dans GMP+FLINT** (via `arb_fpwrap_cdouble_hardy_z`, Phase 2), dont
  `__gmpn_mul_basecase_coreisbr` seul à **16,67%**, ~3,5% cumulés dans le bookkeeping
  des bornes d'erreur Arb (`mag_add`/`mag_div`/`mag_mul`/`mag_set_ui`). Notre propre code
  (`illinois_arb.so`, Phase 1 cache RS) ne coûte que **0,20%** — confirmation chiffrée
  que l'architecture 2-phases est bien conçue.
- **Comparaison `illinois_refine_arb` (Arb/FLINT) vs `illinois_refine` (MPFR pur, 170
  bits)** sur les mêmes 300 brackets : Arb **11,88× plus rapide** (2,95 ms/appel vs 35,05
  ms/appel) **ET ~4 ordres de grandeur plus précis** (erreur 4,6e-11 vs 9,5e-5 vs mpmath
  dps=35 — biais structurel de la RS tronquée en MPFR pur, même à haute précision).
  → **Piste "MPFR pur" écartée définitivement**, ne pas la re-proposer.
- Outils commités (`Riemann_Lab_C`, commit `4df0738`) : `c_modules/gen_brackets.py`,
  `c_modules/perf_harness.py`, `c_modules/compare_arb_vs_mpfr.py`,
  `c_modules/brackets.json` (300 brackets réutilisables).
- **Piste multi-IA (DeepSeek/Claude/Kimi via API) abandonnée** : `scripts/multi_ia_query.py`
  créé (commit `d4a1d15`) puis testé — Claude/Kimi sans clé configurée, DeepSeek en échec
  `402 Insufficient Balance` même après rechargement du compte. Décision hprzeta : coût en
  crédit API non justifié pour l'usage actuel. Script + `.env` retirés (commit `dcffa49`,
  aucune clé n'a jamais été commitée — historique git vérifié propre).

### Prochaine action prioritaire

Poursuivre l'optimisation de `illinois_arb.c` (Phase 2, appel `arb_fpwrap_cdouble_hardy_z`)
**directement via audit de code avec Claude dans une session claude.ai** (pas d'API tierce).
Piste concrète à investiguer : `arb_fpwrap_cdouble_hardy_z` est appelé avec `flags=0`
(précision automatique avec certificat rigoureux) — voir si un budget de précision plus
bas (le résultat final ne nécessite que ~1e-12, pas un certificat formel) permettrait de
réduire le coût GMP/mag_* sans perdre la précision déjà validée (LMFDB < 1e-10, Turing
complet). S'appuyer sur `c_modules/perf_harness.py` + `compare_arb_vs_mpfr.py` pour
mesurer tout changement.

---

## 🔶 Chantier parallèle — Run T=5M v15 arrêté (06/08/2026, décision non tranchée)

### État — décision non tranchée sur la suite

Le run relancé le 04/08 22:48 (PID racine `32270`) a été **tué manuellement par
hprzeta le 06/08**, après **23h20 sans la moindre ligne de progression côté PC2**
(aucune ETA fiable n'a jamais pu être établie malgré plusieurs tentatives d'estimation
— cf. `JOURNAL.md` entrée 04-06/08 pour le détail complet du diagnostic).

- **PC1 : COMPLET et sauvegardé**, indépendamment de l'arrêt de PC2 —
  `calculs/v15_T14_3469744_20260804_224851/zeros_v15_T3469744_20260804_224851.csv`
  (670 Mo, **6 749 092 zéros** sur `[14, 3469743.76]`, attendu N≈6 749 158). Les 8
  workers ont fini entre 6h17 et 11h49, aucune erreur.
- **PC2 : tué à la main** (`pkill -f compute_zeros_v15` via SSH) — **~23h20 de calcul
  perdues, non récupérables** (aucun résultat partiel n'était sur disque). Confirmé
  sain avant l'arrêt (CPU actif en continu, RAM/swap ok, module C `scan_arb.so` bien
  chargé) — juste structurellement trop lent : 2 cœurs physiques / 8 workers
  (oversubscription ×4, vs ×2 sur PC1) + pas de turbo + zone à t la plus élevée du
  run (coût de scan croissant avec t, confirmé empiriquement sur l'ordre de
  complétion des workers PC1).
- `zeta_turbo_off.sh` s'est exécuté automatiquement à la sortie du script (détection
  de l'échec PC2, ret=255) — système confirmé restauré.

**Prochaine action prioritaire — décider de la suite pour T=5M :**
1. Relancer tel quel en acceptant un run PC2 très long (durée réelle inconnue,
   aucun débit PC2 n'a jamais été mesuré) ;
2. Revoir le split PC1/PC2 avant de relancer (moins — voire rien — pour PC2, ou
   réduire son nombre de workers pour limiter l'oversubscription) ;
3. Exploiter uniquement le résultat PC1 déjà acquis pour une investigation partielle
   des 96 manquants du v13, sans couvrir `[3469743.76, 5000000]`.

**Suivi détaillé complet du run (chronologie heure par heure) :** `logs/suivi_run_T5M.md`.

### ⚠️ Incident alimentation résolu (04/08/2026) — lire avant tout run long sur PC1

Le run T=5M v15 lancé le 02/08 20:29 a été **tué par 3 redémarrages non planifiés**
en moins de 24h (cause : PC1 débranché, batterie critique, `HybridSleep` sans
`resume=` configuré → dégénère en extinction sauvage). **Corrigé** :
`CriticalPowerAction=PowerOff` dans `/etc/UPower/UPower.conf` sur PC1. Détail complet
→ `JOURNAL.md` (session 04/08/2026) et `Guide-Linux-Commandes.md` §19.

**Règle à respecter désormais pour tout run long sur PC1 (portable) :** toujours
vérifier `upower -i $(upower -e | grep -i AC)` → `online: yes` (secteur branché)
avant de lancer `zeta-distribute`. `nohup`/`setsid` ne protègent **pas** d'un vrai
`poweroff`/reboot machine, seulement d'une fermeture de session/SSH.

### Chantiers antérieurs clos (détail complet → `JOURNAL.md`)

- **RAG BrainVault** (05/07 → 19/07/2026) : vault ChromaDB opérationnel (838 chunks),
  `scripts/rag_query.py` industrialisé et durci contre l'hallucination
  (`valeurs_non_ancrees()`, commits `86ab0ae`/`01934df`/`3307bad`,
  `Riemann_Lab_C`). Limite connue : ne détecte pas une valeur correcte mal
  attribuée (seulement une valeur absente du contexte).
- **Audit skills Claude Code** (06/07/2026) : 2 désynchronisations corrigées
  (`riemann-lab` refs figées, `phase-c-illinois` divergence réelle v6-v8 vs
  v9-v15) — commits `87ffa12`, `acefd4b`, sync 4 branches.
- **WireGuard hotspot** (05/07/2026) : bug `AllowedIPs` PC4 corrigé, tunnel
  confirmé fonctionnel via endpoint IPv6 depuis hotspot mobile.
- **Prochaine reprise possible (hors run T=5M) :** Anthropic Skilljar — Claude Code
  101 → MCP intro/avancé → Subagents → Agent Skills (pas commencé).

---

## ⚫ Run T=5M v15 — arrêté (6 août 2026 — nuit)

| Élément | État |
|---|---|
| Run T=5M v15 | ⚫ **Arrêté manuellement** — PC2 sans progression 23h20, tué (PID `32270`) |
| PC1 | ✅ Terminé et sauvegardé — 6 749 092 zéros, `[14, 3469743.76]` |
| PC2 | ❌ Tué — ~23h20 de calcul perdues, goulot d'étranglement confirmé (2 cœurs, pas de turbo, zone t la plus élevée) |
| Incident alimentation PC1 | ✅ Corrigé — `CriticalPowerAction=PowerOff` (UPower), secteur vérifié branché |
| Surveillance | ⚫ Arrêtée (TaskStop) |
| Doc | ✅ `Guide-Linux-Commandes.md` §19-20 + `JOURNAL.md` (04-06/08) + `logs/suivi_run_T5M.md` |
| multi_ia_query.py | ❌ Retiré (08/08) — coût API non justifié, voir section « Profiling Phase C » ci-dessus |

---

## ✅ État actuel (4 juillet 2026 — fin de session précédente)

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
| BLOC 5 (sync) | ✅ sync 4 branches + Handoff |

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

*Handoff.md · **8 août 2026** · profiling Phase C (perf + comparaison Arb/MPFR) · piste multi-IA abandonnée · T=5M v15 toujours en attente de décision · ~235 lignes*
