# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **27 juin 2026 (soir)** — P1 fp.siegelz validé · analyse Obj2 · benchmark T=100k reporté après T=5M

---

## 📍 REPRENDRE ICI — Run T=5M EN COURS, attendre la fin avant toute action

### État du run T=5 000 000 (lancé 27/06 16h02)

| Paramètre | Valeur |
|---|---|
| PID | 46040 · workers 46085-46092 |
| Log | `logs/run_v13_T5M.log` |
| Dossier résultats | `calculs/v13_T5000000_20260627_160257/` |
| N(T) attendus | ~10 016 473 zéros |
| STEP | 0.001571 (adaptatif, MARGE=2.0) |
| **ETA** | **28/06 ~20h (optimiste) à 29/06 ~12h (conservatif)** |
| ETA initiale | ~~29/06 ~02h-11h~~ — sous-estimée (scaling Illinois linéaire en N_RS, pas ×3) |
| Goulot | Worker 7 [4.42M–5M] : scan fini ~28/06 00h30 + Illinois ~36h à 9.7 z/s (N_RS=866) |

**État à 22h17 le 27/06 (6h20 écoulées) :**

| Worker | Segment | État | Checkpoint | t courant |
|---|---|---|---|---|
| W0 | [14, 737k] | Illinois ✅ | #596 000 | 374 633 |
| W1 | [737k, 1.39M] | Illinois ✅ | #325 000 | 910 433 |
| W2 | [1.39M, 2.02M] | Illinois début | #80 000 | 1 432 189 |
| W3–W7 | [2.02M, 5M] | **Scan en cours** | — | — |

W3-W7 n'ont pas encore émis de checkpoint — scans longs (N_RS=608 à 866 termes/point).

**Suivi :**
```bash
tail -f ~/projet_zeta/logs/run_v13_T5M.log
ps aux | grep compute_zeros_v13 | grep -v grep
grep -E "RESCAN|Turing|COMPLET|manquant" ~/projet_zeta/logs/run_v13_T5M.log | tail -20
```

### Checklist obligatoire à la fin du run (29/06 ~02h–11h)

```bash
# 1. Turbo OFF (obligatoire en premier)
sudo scripts/zeta_turbo_off.sh

# 2. Analyser le résultat
grep -E "Turing|COMPLET|manquant|zéros trouvés" logs/run_v13_T5M.log | tail -30

# 3. Committer v13 sur Riemann_Lab_C (NON commité pendant le run)
git status  # vérifier pas de .mcp.json
git add scripts/zeta_distribute.py src/calculs/optimisation/compute_zeros_v13.py
git commit -m "feat(v13): fp.siegelz [14,65] + rescan ciblé déficit (STEP/2) + MARGE=2.0"
git push origin Riemann_Lab_C

# 4. Sync 4 branches
git checkout Riemann_Lab_IA && git merge Riemann_Lab_C && git push origin Riemann_Lab_IA
git checkout main && git merge Riemann_Lab_C && git push origin main
git checkout Riemann_Lab_Test && git merge Riemann_Lab_C && git push origin Riemann_Lab_Test
git checkout Riemann_Lab_C

# 5. Benchmark T=100k (P2)
sudo scripts/zeta_turbo_on.sh
printf "100000\nO\n" | python src/calculs/optimisation/compute_zeros_v13.py 2>&1 | tee logs/bench_v13_T100k_post5M.log
sudo scripts/zeta_turbo_off.sh
```

---

## 📊 État condition Objectif 2 : T=100k < 5 min

| Scénario | T=100k estimé | Atteint ? |
|---|---|---|
| v13 actuel (mesuré 27/06) | **8.50 min** | ❌ |
| + P1 fp.siegelz [14,65] (non commité) | ~8.50 min (~0s gain) | ❌ |
| + TOL_ARB 1e-12 → 1e-9 (×1.4) | ~6.1 min | ❌ |
| **+ v14 Illinois hybride Z_double→Arb (×8)** | **~1.1 min** | **✅** |

**Gap actuel :** 8.50 min → 5 min → **×1.70 à combler. Seule voie : v14.**

### v13 modifié (non commité — sur Riemann_Lab_C)

| Fichier | Modification | Statut |
|---|---|---|
| `compute_zeros_v13.py` | P1 : affinage [14,65] → `mp.fp.findroot(mp.fp.siegelz, ...)` | Validé T=1000 ✅, **non commité** |
| `compute_zeros_v13.py` | rescan ciblé `rescan_segments_deficit()`, MARGE=2.0 | Validé T=1000 ✅, **non commité** |
| `scripts/zeta_distribute.py` | overlap pivot + `fusionner_csv` généralisée | Non commité (ne pas committer — à rediscuter) |

> **Note P1 :** L'optimisation fp.siegelz était documentée pour v4.1 (×40 vs mp.siegelz dps=35).
> En v13, le backend est déjà `arb_hardy_z` (×27 vs mpmath). Le gain P1 réel pour T=100k
> est < 0.5s (seulement ~18 zéros dans [14,65]). Validé T=1000 : 14 zéros, précision 1e-13 ✅.

---

## 🚀 Prochaine priorité après T=5M : v14 — Illinois hybride Z_double→Arb

**Fichier cible :** `src/calculs/optimisation/c_modules/illinois_arb.c`

**Principe :** dans `illinois_refine_arb`, les ~25 itérations utilisent toutes Arb (~0.77 ms×892 termes = 688 ms/zéro à T=5M). L'optimisation : Z_double pour converger [|b-a|→1e-6] en ~20 iter rapides, puis Arb pour les 2–3 dernières itérations (TOL=1e-12).

```
Actuel  : ~25 appels Arb × 892 termes Arb = ~22 400 ops/zéro → lent
Hybride : ~20 appels Z_double + 3 appels Arb × 892 = ~2 700 ops/zéro → ×8
Impact  : T=100k 8.50 min → ~1.1 min ✅  |  T=5M ~35h → ~4–5h
```

**Condition préalable :** Z_double valide pour |b-a| > 1e-6 à T=5M (erreur RS ~1e-4 → signe
fiable tant que bracket >> 1e-4). À vérifier après commit v13 sur premier zéro grand-t.

**Effort estimé :** 2 jours. Après v14, condition Obj2 atteinte → démarrer Objectif 2.

---

## 🏁 Références T=100k

| Version | Temps | Vitesse | Turing | Algorithme clé |
|---|---|---|---|---|
| v12 | 8.8 min | 261 z/s | COMPLET ✅ | Illinois Z_rs_double + 2 Newton Arb |
| **v13 PC1 seul** | **8.50 min** | **271 z/s** | **COMPLET ✅** | T_SEUIL=65, TOL 1e-12 |
| **v13 distribué** | **8.50 min mur** | — | **COMPLET ✅** | PC1+PC2, 138 069 zéros |
| v14 (estimé) | **~1.1 min** | ~2 000 z/s | — | Illinois hybride Z_double→Arb |

---

## ⚠️ Contraintes actives

- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant
- `scripts/zeta_distribute.py` : modifications non commitées (ne pas committer sans validation)
- `STEP` adaptatif obligatoire — ne pas revenir à STEP=0.010 fixe
- Turbo : toujours `turbo_on.sh` avant un run, `turbo_off.sh` après
- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas l'utiliser
- PDF de rapports → `pdf/<sujet>/` sur `Riemann_Lab_IA` uniquement

---

## 🖧 Cluster

| Hostname | IP | OS | Rôle |
|---|---|---|---|
| `zeta-icor7` | [IP_PC1] | Ubuntu · i7 4c | Calcul principal + orchestration |
| `zeta-calc-second` | [IP_LAN] | Debian · Core2Duo | Calcul auxiliaire |
| `zeta-backup` | [IP_PC3] | Ubuntu · Pentium | Backup rsync+rclone |
| `zeta-secure` | [IP_PC4] | OpenBSD 7.9 | Bastion WireGuard VPN |

---

*Handoff.md · 27 juin 2026 (soir) · run T=5M en cours (ETA 29/06 ~02h–11h) · P1 fp.siegelz validé T=1000 · Obj2 : v14 requis (8.50 min → 5 min, gap ×1.70) · benchmark T=100k en attente fin T=5M · ~120 lignes*
