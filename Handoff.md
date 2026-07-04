# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **4 juillet 2026** — v14 commitée · benchmark T=100k mesuré · Handoff actualisé

---

## 📍 REPRENDRE ICI — Prochaine étape : v15 ou run T=5M avec v14

### État actuel (4 juillet 2026)

| Élément | État |
|---|---|
| Run T=5M (v13) | ✅ Terminé — 10 016 377 zéros / 10 016 473 attendus (96 manquants) |
| v13 | ✅ Commitée sur 4 branches (commit a0e6e41) |
| v14 | ✅ Commitée sur 4 branches (commit d4b3611) |
| Benchmark v14 T=100k | ✅ 7.7 min, 299 z/s, 20/20 LMFDB, Turing COMPLET |

---

## 📊 Tableau des versions — T=100k

| Version | Temps | Vitesse | Turing | Algorithme clé |
|---|---|---|---|---|
| v12 | 8.8 min | 261 z/s | COMPLET ✅ | Illinois Z_rs_double + 2 Newton Arb |
| v13 | 8.50 min | 271 z/s | COMPLET ✅ | T_SEUIL=65, TOL 1e-12 |
| **v14** | **7.7 min** | **299 z/s** | **COMPLET ✅** | cache log_n/isqrt_n RS |
| v15 (objectif) | **< 5 min** | > 460 z/s | — | à définir (voir ci-dessous) |

---

## 📊 Analyse v14 — ce qui a marché et ce qui n'a pas marché

### Ce qui a marché

Cache statique `log_n_cache[]` + `isqrt_n_cache[]` dans `illinois_arb.c` et `scan_arb.c` :
- Gain mesuré : ×1.10 sur T=100k (8.50 → 7.7 min)
- T=10k : ×2.17 apparent (N_RS petit → cache très efficace)

### Ce qui n'a PAS marché (piège à ne pas retomber)

**1 Newton Z_arb au lieu de 2 en Phase 2 :** Erreur ~1e-6 pour t ≈ 65-77 (score LMFDB 14/20).

Cause : le biais Z_rs O(t^{-5/4}) positionne le pseudo-zéro Phase 1 à ~biais/|Z'| du vrai zéro.
À t=65 : biais ≈ 5e-3 → pseudo-zéro à ~5e-3. 1 Newton depuis 5e-3 → erreur ~1.75e-6 >> tol.
Solution v13 (gardée en v14) : 2 Newton avec early-exit (`if |Zt| < tol return`).
En pratique, pour t > ~50 000 : k=0 retourne immédiatement → 1 seul Z_arb effectif.

### Analyse du goulot Illinois

| Composant | Coût à T=100k | % du temps total |
|---|---|---|
| Illinois Phase 2 (Newton Z_arb) | ~3.6 ms/zéro | ~98% |
| Illinois Phase 1 (Z_rs cache) | ~0.02 ms/zéro | ~0.5% |
| Scan (Z_double C) | ~0.02 ms/zéro | ~0.5% |

**Le goulot est Phase 2 (Z_arb), qui ne peut pas être facilement accéléré.**
Z_arb = `arb_fpwrap_cdouble_hardy_z` (~1.8 ms à T=50k moyen). Interface externe → pas de levier direct.

---

## 🚀 Pistes v15 — pour passer sous 5 min

### Gap à combler : 7.7 min → 5 min = ×1.54

**Piste A — Réduire le nombre d'appels Z_arb (Phase 2)**

En v13/v14, Phase 2 : `dZ` calculé via Z_rs (2 appels), puis `Zt = Z_arb`. Total : 2 Z_rs + 1 Z_arb par iter, 2 iter max.

Idée : précalculer la dérivée numérique `dZ` avec h=1e-6 (au lieu de 1e-4) → dérivée plus précise → 1 seul Newton suffisant pour t > 10 000 (au lieu de 50 000).

Au lieu de 4 Z_rs + 2 Z_arb (pour t < 50k), on ferait : 2 Z_rs + 1 Z_arb pour t > 10k.
N(10k) ≈ 10 137 zéros sur 138 064 (7.3%).
Gain sur 92.7% des zéros : 1 Z_arb au lieu de 2 → ×1.9 sur Phase 2.
Gain global : ×(1/( 0.073 + 0.927/2 )) ≈ **×1.86** → T=100k : 7.7/1.86 ≈ **4.1 min** ✅

**À valider :** est-ce que h=1e-6 + 1 Newton suffit pour t=10 000 ?
Biais Z_rs(t=10 000) ≈ 0.305 × 10000^{-5/4} ≈ 1.71e-6.
Erreur 1 Newton depuis 1.71e-6 ≈ (1.71e-6)² = 2.9e-12 ≈ tol → **limite, à tester**.

**Piste B — illinois_arb_v2.c avec arb_fpwrap à précision réduite**

`arb_fpwrap_cdouble_hardy_z` avec flags=0 calcule avec des garanties strictes (précision interne élevée). Si on peut passer flags=2 (ou un autre flag) pour une précision réduite acceptable pour tol=1e-9, le calcul serait plus rapide. **À investiguer dans la doc FLINT**.

**Piste C — Méthode hybride dps=15 pour Phase 2**

Remplacer Z_arb par `mp.fp.siegelz` (float64 natif, sans overhead mpmath) appelé depuis C via embedded Python ou via ctypes Python. Mais d'après les mesures : arb est ×27 plus rapide que mp.fp.siegelz pour Z(t). Cette piste est contre-productive.

**Piste D (recommandée pour v15) — Tester Piste A avec seuil t=10k**

Modifier `illinois_arb.c` Phase 2 : si `t_curr > 10000` → 1 seul Newton. Sinon 2.
Benchmark immédiat sur T=10k et T=100k pour valider LMFDB et Turing.

---

## 🔍 96 zéros manquants T=5M — statut

Le rescan STEP/2 n'a récupéré que +1 zéro net. Les 96 restants résistent.
Cause probable : paires de zéros proches dont le bracket traverse 2 pas STEP consécutifs
(les changements de signe se compensent). Rescan STEP/3 ou STEP/4 nécessaire.

**Décision :** investiguer lors du prochain run T=5M avec v14. Ne pas investiguer maintenant.

---

## ⚠️ Contraintes actives

- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant
- `STEP` adaptatif obligatoire — ne pas revenir à STEP fixe
- Turbo : toujours `turbo_on.sh` avant run long, `turbo_off.sh` après
- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas l'utiliser
- **Illinois Phase 2 : garder 2 Newton avec early-exit** — 1 Newton fixe → erreur 1e-6 pour t < 200

---

## 🖧 Cluster

| Hostname | IP | OS | Rôle |
|---|---|---|---|
| `zeta-icor7` | [IP_PC1] | Ubuntu · i7 4c | Calcul principal + orchestration |
| `zeta-calc-second` | [IP_LAN] | Debian · Core2Duo | Calcul auxiliaire |
| `zeta-backup` | [IP_PC3] | Ubuntu · Pentium | Backup rsync+rclone |
| `zeta-secure` | [IP_PC4] | OpenBSD 7.9 | Bastion WireGuard VPN |

---

*Handoff.md · 4 juillet 2026 · v14 commitée (7.7 min T=100k, ×1.10 vs v13) · piste v15 : seuil 1 Newton t>10k · ~95 lignes*
