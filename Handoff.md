# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **4 juillet 2026** — v15 active · Objectif 2 démarré · sync 4 branches

---

## 📍 REPRENDRE ICI — Prochain jalon : Objectif 2

### Prochaine action prioritaire

**Démarrer Objectif 2 — agent IA autonome de recherche mathématique.**

La condition préalable (T=100k < 5 min) est atteinte le 04/07/2026 avec v15 (4.4 min). ✅

Étapes Objectif 2 :
1. Anthropic Skilljar : Claude Code 101 → MCP intro/avancé → Subagents → Agent Skills
2. MCP → connexion GitHub / wiki (`.mcp.json` — ne jamais commiter)
3. RAG vault : ChromaDB + LlamaIndex sur `/mnt/vault_rag` (SSD Micron 1100 256 Go)
4. Agent capable de : publier sur le site, générer les rapports v→v+1, envoyer les résultats

**Alternative :** run T=5M avec v15 pour investigation des 96 manquants (~18h estimé).

### À reprendre aussi — vérif WireGuard hotspot (secondaire, pas bloquant)

`wg_auto.sh` créé + dispatcher NetworkManager + sudoers installés (session 04/07/2026).
Cause racine du blocage tunnel trouvée et corrigée sur PC4 : `AllowedIPs` vide pour le
peer PC1 (doublon `wgaip [WG_PC1]/32` sur le mauvais peer dans `/etc/hostname.wg0`),
corrigé en live (`wg set`) + fichier persistant. **Reste à faire :** retester depuis un
hotspot mobile (endpoint IPv6 si le forfait bloque le handshake IPv4 — voir §
« Cause racine » du hotspot) pour confirmer que ping/SSH passent bien maintenant à
travers le tunnel. Détails complets → `Diagnostic-WireGuard-Hotspot.md`.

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
