# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **16 juin 2026 — session monitor 4/4 + zeta_tmux.sh**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_C`

**Commande de reprise (PC1) :**
```bash
cd ~/projet_zeta
source zeta_env/bin/activate
zeta-cluster    # ouvre tmux session 4 panneaux colorés + monitor
```

---

## ✅ Session du 16 juin 2026 — travail accompli

### Monitor cluster 4/4 opérationnel

| Machine | Fix | Résultat |
|---|---|---|
| PC1 `zeta-lab` | — | ✅ OK (référence) |
| PC2 `zeta-calc-second` | — | ✅ OK |
| PC3 `zeta-backup` | Python 3.5 : f-strings → `.format()` + `PYTHONNOUSERSITE=1` | ✅ OK |
| PC4 `zeta-secure` | CPU via `top -b -n 1` (pas `/proc/stat`) + `len(p) >= 5` | ✅ OK |

**Fichiers modifiés :**
- `scripts/zeta_monitor.py` — fixes PC3 Python 3.5 + PC4 OpenBSD CPU
- `scripts/zeta_tmux.sh` — **NOUVEAU** session tmux `zeta-cluster` 4 panneaux colorés
- `~/.bashrc` PC1 — alias `zeta-cluster` ajouté
- **Push Riemann_Lab_C** — commit `3d1561d`

### Documentation wiki mise à jour
- `Guide-Linux-Commandes.md` — §12 tmux enrichi (split-window, send-keys, select-pane -P, alias) · §15 Python 3.5 compat (NOUVEAU)
- `Architecture-Cluster-Zeta.md` — statuts PC3/PC4 monitor + §17 zeta_monitor.py + zeta_tmux.sh

---

## 🚀 Prochaine action prioritaire

> **v13 — Distribution PC1 + PC2**
> Implémenter le découpage par fenêtres T pour distribuer le calcul sur `zeta-lab` (8W) + `zeta-calc-second` (2W).

**Étapes :**
1. Préparer PC2 : copier `compute_zeros_v12.py` + venv Python + mpmath/numpy
   ```bash
   rsync -avz ~/projet_zeta/src/ zeta-calc-second:~/projet_zeta/src/
   ssh zeta-calc-second "python3 -m venv ~/projet_zeta/zeta_env && \
     ~/projet_zeta/zeta_env/bin/pip install mpmath numpy"
   ```
2. Implémenter `compute_zeros_v13.py` — orchestrateur distribué :
   - PC1 : segments `[14, T/2]`
   - PC2 : segments `[T/2, T]` via SSH + nohup
   - Agrégation résultats → CSV unique → Turing validation
3. Tester d'abord T=10 000 (référence : 10 137 zéros en 2.58 min sur PC1 seul)

---

## 🏁 État du calcul

### Référence T = 100 000

| Version | Temps | Vitesse | Turing | LMFDB | Note |
|---|---|---|---|---|---|
| v7 | 30.9 min | 74.5 z/s | COMPLET ✅ | 19/20 | avec turbo |
| v9 | 26.6 min | 86.5 z/s | COMPLET ✅ | 19/20 | avec turbo |
| v10 | 23.7 min | 97.1 z/s | COMPLET ✅ | 19/20 | W=8 + turbo |
| **v12 hybride** | **8.8 min ✅** | **261 z/s** | **COMPLET ✅** | **20/20 ✅** | Illinois Z_rs + 2 Newton Arb |

**Gain global v1 → v12 : ×20 000+** (21h → 8.8 min)

### Référence T = 10 000

| Version | Temps | Zéros | Note |
|---|---|---|---|
| v12 hybride | 2.58 min | 10 137 | sur PC1 seul |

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
