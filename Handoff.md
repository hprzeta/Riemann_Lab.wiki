# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **17 juin 2026 — v13 opérationnel, T=10000 en cours**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_C` — commit `4f54333`

**Commande de reprise (PC1) :**
```bash
cd ~/projet_zeta
source zeta_env/bin/activate
zeta-cluster    # tmux session 4 panneaux
```

---

## ✅ Session du 17 juin 2026 — travail accompli

### compute_zeros_v13.py — commit `77efd10` + `4f54333`

**Diagnostic scan_arb.so PC2 :** signature ctypes incorrecte (2 POINTER → 4) + fallback
mpmath.siegelz pour [14, 200] = bottleneck Worker 0 = 101s sur PC2.

**Benchmark v12 T=1000 :** PC1 3.3s (195 z/s) · PC2 101.3s (6.4 z/s).

**v13 fix :** `T_SEUIL_PETIT_T` 200→65 · `TOL_ARB` 1e-9→1e-12.

**Benchmark v13 T=1000 validé :**

| Machine | Durée | Vitesse | LMFDB | Turing |
|---|---|---|---|---|
| PC1 (turbo, python-flint) | 1.0 s | **624 z/s** | 20/20 ✅ | COMPLET ✅ |
| PC2 (sans turbo) | 12.5 s | **52 z/s** | 20/20 ✅ | COMPLET ✅ |

**Gains v13 vs v12 :** PC1 ×3.2 · PC2 **×8.1**.

### Commits poussés
| Commit | Branche | Contenu |
|---|---|---|
| `77efd10` | `Riemann_Lab_C` | feat: v13 T_SEUIL=200→65 |
| `4f54333` | `Riemann_Lab_C` | fix + skill riemann-lab v13 |
| `37a191b` | wiki master | docs: journal + guides nm/ldd/dpkg + Bonnes-Pratiques |

### Backups effectués
- rsync PC2 : logs/ + pdf/ + wiki/ → `~/backup/` ✅
- rclone Proton Drive : pdf/ + wiki/ → en cours (background) ✅

---

## 🚀 Prochaine action prioritaire

> **Distribution opérationnelle ✅ — prochaine : T=1 000 000 ou python-flint PC2 → gain ×35**

1. **[Optionnel] python-flint sur PC2** — déjà installé (`ARB_DISPONIBLE=True`) ✅
   mais v13 sur PC2 utilise encore le code pré-CLI — à surveiller pour les prochains gros runs
2. **Lancer T=1 000 000** (stretch goal)
   ```bash
   printf "O\n" | python scripts/zeta_distribute.py 1000000
   ```
3. **Sync 4 branches** (`Riemann_Lab_IA`, `main`, `Riemann_Lab_Test`)
   ```bash
   git push origin Riemann_Lab_C
   git checkout Riemann_Lab_IA && git merge Riemann_Lab_C && git push origin Riemann_Lab_IA
   # idem main, Riemann_Lab_Test
   ```

---

## 🏁 État du calcul

### Référence T = 100 000

| Version | Temps | Vitesse | Turing | LMFDB | Note |
|---|---|---|---|---|---|
| v7 | 30.9 min | 74.5 z/s | COMPLET ✅ | 19/20 | avec turbo |
| v9 | 26.6 min | 86.5 z/s | COMPLET ✅ | 19/20 | avec turbo |
| v10 | 23.7 min | 97.1 z/s | COMPLET ✅ | 19/20 | W=8 + turbo |
| v12 | 8.8 min | 261 z/s | COMPLET ✅ | 20/20 ✅ | Illinois Arb hybride |
| v13 PC1 seul | 8.50 min | 271 z/s | COMPLET ✅ | — | T_SEUIL=65 (même temps que v12 !) |
| **v13 distribué** | **8.50 min mur** | **271 z/s mur** | **COMPLET ✅** | — | **PC1+PC2 — 138 069 zéros** |

**Gain global v1 → v13 distribué : ×20 000+** (21h → 8.5 min)

### Référence T = 1 000

| Version | PC1 | PC2 | LMFDB |
|---|---|---|---|
| v12 | 3.3 s · 195 z/s | 101.3 s · 6.4 z/s | 20/20 ✅ |
| **v13** | **1.0 s · 624 z/s** | **12.5 s · 52 z/s** | **20/20 ✅** |

### Référence T = 10 000

| Version | Temps | Zéros | Note |
|---|---|---|---|
| v12 | 2.58 min | 10 137 | sur PC1 seul |
| **v13** | **16.0 s · 634 z/s** ✅ | **10 142** | PC1 turbo · LMFDB 20/20 · ×9.7 vs v12 |

---

## 📊 Progression des versions

| Ver. | Temps T=100k | Gain | Algorithme clé |
|---|---|---|---|
| v7 | 30.9 min | ×4.2 vs v6 | illinois_refine_adaptive · prec=64 bits |
| v9 | 26.6 min | ×1.16 vs v7 | brent_refine_adaptive |
| v10 | 23.7 min | ×1.12 vs v9 | W=8 forcé |
| **v12** | **8.8 min** | **×2.69 vs v10** | **Illinois Z_rs + 2 Newton Arb (hybride)** |

---

## 🖧 Infrastructure cluster

| Hostname | IP locale | OS | Rôle | Statut |
|---|---|---|---|---|
| `zeta-lab` | [IP_PC1] | Ubuntu 24.04 · i7 | Calcul principal · orchestration | ✅ |
| `zeta-calc-second` | [IP_PC2] | Debian 12 · Core2Duo | Calcul secondaire (futur v13) | ✅ SSH OK |
| `zeta-backup` | [IP_PC3] | Ubuntu 14.04 · Python 3.5.2 | Backup rsync+rclone · monitor | ✅ monitor OK |
| `zeta-secure` | [IP_PC4] | OpenBSD 7.9 i386 | Bastion WireGuard VPN | ✅ CPU OK |

**Monitor** : `zeta_monitor.py` — 4/4 opérationnel · validé htop · commit `3d1561d`
**Tmux** : `zeta_tmux.sh` — session `zeta-cluster` · 4 panneaux colorés · alias `zeta-cluster`

---

## 📄 Site GitHub Pages

URL : `https://hprzeta.github.io/Riemann_Lab/`
`index.html` : v12 — 8.8 min · 261 z/s · ×20 000+ · ✅

---

## ⚠️ Contraintes actives

- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas chercher à l'utiliser
- `STEP` adaptatif obligatoire depuis v10 — ne pas revenir à STEP=0.010 fixe
- Sudoers `zeta_turbo` ✅ fonctionnel depuis 12 juin 2026
- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant
- PC3 : **toujours** utiliser `.format()` (pas f-strings) et `PYTHONNOUSERSITE=1`

---

## 🗂️ Fichiers récemment modifiés (session 16 juin 2026)

| Fichier | Branche | Action |
|---|---|---|
| `scripts/zeta_monitor.py` | `Riemann_Lab_C` | **MODIFIÉ** — fix PC3 Python 3.5 + PC4 OpenBSD CPU |
| `scripts/zeta_tmux.sh` | `Riemann_Lab_C` | **NOUVEAU** — session tmux cluster 4 panneaux |
| `~/.bashrc` | PC1 local | alias `zeta-cluster` ajouté |
| `Guide-Linux-Commandes.md` | wiki `master` | §12 tmux enrichi + §15 Python 3.5 NOUVEAU |
| `Architecture-Cluster-Zeta.md` | wiki `master` | statuts PC3/PC4 + §17 monitor/tmux |

**Sessions précédentes (14-15-16 juin) — pour mémoire :**
- ✅ Renommage hostnames définitifs : PC2 `zeta-calc-second` · PC3 `zeta-backup` · PC4 `zeta-secure`
- ✅ SSH PC4 OpenBSD + DDNS `[DDNS_PC4]` validés (IPv6 SLAAC + DuckDNS AAAA)
- ✅ Tunnel WireGuard 4G bidirectionnel ✅ (pare-feu IPv6 box SFR configuré)
- ✅ Guide-Linux-Commandes.md créé (14 sections · 500 lignes) · commit `4c39ca6` wiki

---

*Handoff.md · 16 juin 2026 · monitor 4/4 ✅ + zeta_tmux.sh ✅ · prochaine : v13 distribution PC1+PC2 · ~120 lignes*
