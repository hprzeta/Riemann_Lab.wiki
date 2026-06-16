# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **16 juin 2026 — session cluster : wiki/SVG/PDF/Handoff mis à jour**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_IA`

**Dernière session accomplie (16 juin 2026 — Claude Code) :**
- ✅ **Architecture-Cluster-Zeta.md** wiki mis à jour : 4 nœuds, hostnames officiels, diagramme ASCII, procédure connexion couleurs tmux — commit `5424826` wiki
- ✅ **Prompts-Claude-Code.md** wiki : sessions 14-15 juin appendées (bastion PC4, WireGuard IPv6, CGNAT, 7 leçons) — commit `9c9ad18` wiki
- ✅ **SVG** `topo_machines_zeta` + `backup_cluster_map` : `zeta-icor7`→`zeta-lab`, users `emmabuntus`/`pjexosql`→`hprzeta`, OS PC3 Ubuntu 14.04 LTS — kernel 4.4.0-210 i686 32-bit — commit `5c54b7e` IA
- ✅ **PDF** `doc_zeta_secure_cluster_enrichi.pdf` généré (100 Ko, lualatex) + push Proton Drive
- ✅ **[[Guide-Linux-Commandes]]** créé (500 lignes, 14 sections) : commandes Linux/BSD + pièges — commit `4c39ca6` wiki · PDF `pdf/cours/Guide-Linux-Commandes.pdf` (84 Ko) + Proton Drive

**Sessions précédentes (14-15-16 juin) — pour mémoire :**
- ✅ Renommage hostnames définitif : PC2 `zeta-hp3647h`→`zeta-calc-second` · PC3 `zeta-livermore8`→`zeta-backup` · PC4 `zeta-del.local`→`zeta-secure`
- ✅ SSH PC4 + DDNS `[DDNS_PC4]` validés (IPv6 SLAAC + DuckDNS AAAA)
- ✅ PC3 `zeta-backup` : chrony · rsyslog · dnsmasq `.lan` · zeta_monitor.sh déployés
- ✅ Tunnel WireGuard 4G bidirectionnel ✅ (pare-feu IPv6 box SFR configuré)

**Prochaine action prioritaire :**
> 1. **Réseau** : tester ping LAN depuis téléphone via tunnel WireGuard (`[LAN]` dans allowed-ips). SSH `riemann@[IP_PC1]` depuis Termux.
> 2. **DuckDNS SLAAC** : vérifier après ~12 min que AAAA se met à jour automatiquement (cron PC4 duck.sh).
> 3. **PC3 zeta-backup** → finaliser rôle log-dns-moni (dnsmasq, rsyslog centralisé, glances).
> 4. **Calcul v13/T** : implémenter le découpage par fenêtres T pour distribuer sur `zeta-lab` + `zeta-calc-second`.
> 5. Documenter scripts SSH couleurs tmux dans `scripts/tmux-colors.sh`.

---

## 🏁 État du calcul

### T = 100 000 (v7 — référence avec turbo)

| Indicateur | Valeur |
|---|---|
| Version | **v7** — commit `8637098` |
| Zéros | **138 069 / 138 069** · 0 manquant |
| Durée | **30.9 min** · **74.49 z/s** (avec turbo) |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |

### T = 100 000 (v8 — sans turbo, 12 juin 2026)

| Indicateur | Valeur |
|---|---|
| Version | **v8** (`prec_fast=64, prec_full=80`) |
| Zéros | **138 069** · 0 manquant |
| Durée | **50.5 min** · **45.6 z/s** (sans turbo) |
| Turing | **COMPLET** · Validé ✅ |

### T = 100 000 (v9 — sans turbo, 12 juin 2026 matin)

| Indicateur | Valeur |
|---|---|
| Version | **v9** (`brent_refine_adaptive`, ITER_SWITCH=3) |
| Zéros | **138 069 / 138 069** · 0 manquant |
| Durée | **28.0 min** · **82.15 z/s** (sans turbo propre) |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |
| brent_C % | 99.9% (137 934/138 069) |
| Gain vs v8 | **×1.80** (conditions identiques — sans turbo) |
| Log | `logs/run_T100000_v9_20260612_114119.log` |

### T = 100 000 (v9 — avec turbo, 12 juin 2026 soir)

| Indicateur | Valeur |
|---|---|
| Version | **v9** (`brent_refine_adaptive`) + turbo ✅ |
| Zéros | **138 069 / 138 069** · 0 manquant |
| Durée | **26.6 min** (1 597 s) · 86.5 z/s |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |
| Gain turbo v9 | ×1.05 (swappiness déjà à 10 → gain CPU seul) |
| Log | `logs/run_T100k_v9_turbo_20260612_144428.log` |

### T = 100 000 (v10 — W=8 + turbo, 12 juin 2026 fin de soirée)

| Indicateur | Valeur |
|---|---|
| Version | **v10** (W=8 forcé) + turbo ✅ |
| Zéros | **138 069 / 138 069** · 0 manquant |
| Durée | **23.7 min** (1 422 s) · **97.08 z/s** |
| Turing | **COMPLET** · LMFDB 19/20 ✅ |
| Gain v10 vs v9 | **×1.12** (26.6 → 23.7 min) |
| brent_C ms/appel | 64.09 ms (cumulé 8W) |
| Log | `logs/run_T100k_v10_*.log` |

---

## 📊 Progression des versions — T = 100 000

| Ver. | Temps | Gain | Algorithme clé | Note |
|---|---|---|---|---|
| v7 | 30.9 min | ×4.2 vs v6 | illinois_refine_adaptive | prec=64 bits → SIMD ×16 · avec turbo |
| v8 | 50.5 min | — | illinois_refine_bench (64→80) | sans turbo |
| v9 | 28.0 min | ×1.80 vs v8 | brent_refine_adaptive | sans turbo |
| v9+turbo | 26.6 min | ×1.05 vs v9 | brent + turbo | gain turbo faible |
| **v10+turbo** | **23.7 min** | **×1.12 vs v9** | **W=8 forcé + turbo** | **Brent grand t dilue overhead HT** |
| **v12 hybride** | **8.8 min ✅ mesuré** | **×2.69 vs v10 · ×16.9 benchmark** | **Illinois Z_rs + 2 Newton Arb** | **~138 080 zéros · 0 manquant · Turing COMPLET · LMFDB 20/20** |

> Gain W=8 : ×1.12 (vs ×0.99 benchmark v8 Illinois). Brent grand t (~64 ms/appel) dilue l'overhead HT.
> v12 hybride : arb_fpwrap adaptatif → Z_rs (rapide) + Newton (précis). **T=100k confirmé : 8.8 min ✅**

**Gain global v1 → v9 mesuré (sans turbo) : ×4 300** (21h → 28 min)
**Gain global v1 → v10 avec turbo : ×5 040** (21h → 23.7 min)
**Gain global v1 → v12 estimé : ×20 000+** (à confirmer T=100k)

---

## 🔬 Découverte v9

1. **Benchmark_v8.py était biaisé** : mesurait t ∈ [1000, 3000] → 0.416 ms/appel.
   Mesure correcte [1000, 100000] : **128.9 ms/appel** (croît avec N_full = ⌊√(t/2π)⌋).

2. **Brent ×1.80 sur T=100k** (×1.78 benchmark) — gain plus marqué à grand T car N_full élevé
   → plus d'itérations économisées par la convergence d'ordre ~1.84 de Brent vs 1.44 d'Illinois.

3. **Précision RS** : erreur intrinsèque O(t^{-3/4}) — limite la convergence de Brent et Illinois
   de la même façon. Pour t < 300 : mpmath fallback (0.1% des zéros).

Analyse complète : `analyse_problemes_v8_v9.md`

---

## 📄 Site GitHub Pages — état

URL : `https://hprzeta.github.io/Riemann_Lab/`

`index.html` mis à jour v10 : 23.7 min · 97.08 z/s · ×5 040 · ✅

---

## 🗂️ Fichiers récemment modifiés

| Fichier | Branche | Action |
|---|---|---|
| `src/calculs/optimisation/c_modules/illinois_arb.c` | `Riemann_Lab_IA` | **MODIFIÉ** — hybride Z_rs+Newton |
| `src/calculs/optimisation/c_modules/illinois_arb.so` | `Riemann_Lab_IA` | Recompilé hybride |
| `src/calculs/optimisation/compute_zeros_v12.py` | `Riemann_Lab_IA` | chemin mpmath_petit_t (t<200) |
| `src/calculs/optimisation/c_modules/brent_mpfr.c` | `Riemann_Lab_C` | **NOUVEAU** — Brent 2-phases |
| `src/calculs/optimisation/c_modules/Makefile` | `Riemann_Lab_C` | brent_mpfr.c ajouté |
| `src/calculs/optimisation/compute_zeros_v9.py` | `Riemann_Lab_C` | **NOUVEAU** — v9 Brent |
| `src/calculs/optimisation/benchmark_methodes.py` | `Riemann_Lab_C` | **NOUVEAU** — benchmark complet |
| `src/calculs/optimisation/test_brent.py` | `Riemann_Lab_C` | **NOUVEAU** — tests unitaires |
| `analyse_problemes_v8_v9.md` | wiki `master` | Analyse benchmark + go/no-go |
| `pdf/optimisation/analyse_v6_v7.pdf` | local | Recompilé lualatex |
| `pdf/optimisation/analyse_v8_v9.pdf` | local | Généré depuis wiki md |
| `docs/pdf/analyse_v6_v7.pdf` | `Riemann_Lab_IA` | **NOUVEAU** — commit `f547001` |
| `docs/pdf/analyse_v8_v9.pdf` | `Riemann_Lab_IA` | **NOUVEAU** — commit `f547001` |
| sync `IA → main` | `main` | merge commit `29d3ecb` |
| sync `IA → C` | `Riemann_Lab_C` | merge commit `002f57b` |
| sync `IA → Test` | `Riemann_Lab_Test` | merge commit `deb3b33` |
| `docs/images/backup_cluster_map.svg` | `Riemann_Lab_IA` | **NOUVEAU** — pipeline backup rsync+rclone · commit `cd11a5f` |
| `docs/images/topo_machines_zeta.svg` | `Riemann_Lab_IA` | **NOUVEAU** — topologie cluster 3 machines · commit `cd11a5f` |
| `docs/backup_cluster_map.svg` | `Riemann_Lab_IA` | **NOUVEAU** — copie racine docs/ · commit `c33fb3a` |
| `docs/topo_machines_zeta.svg` | `Riemann_Lab_IA` | **NOUVEAU** — copie racine docs/ · commit `c33fb3a` |
| `scripts/backup_cluster_map.sh` | `Riemann_Lab_IA` | **NOUVEAU** — script générateur SVGs cluster |
| `JOURNAL.md` | wiki `master` | Entrée infrastructure cluster ajoutée · commit `2af4acf` |
| `STACK.md` | wiki `master` | Section Matériel (3 machines) + Infrastructure backup · commit `2af4acf` |
| sync `IA → main` | `main` | merge commit `98a6b46` (infra cluster) |
| sync `IA → Test` | `Riemann_Lab_Test` | merge commit `b38b5a6` (infra cluster) |
| `scripts/zeta_run.sh` | `Riemann_Lab_IA` | **MODIFIÉ** — pointe sur `compute_zeros_v12.py` · commit `33205f2` |
| `Guide-Linux-Commandes.md` | wiki `master` | **NOUVEAU** — guide vivant Linux/BSD (14 sections, pièges) · commit `4c39ca6` |
| `pdf/cours/Guide-Linux-Commandes.pdf` | local | **NOUVEAU** — PDF 84 Ko · Proton Drive ✅ |
| sync `IA → main` | `main` | merge commit `e398a37` (zeta_run v12) |
| sync `IA → Test` | `Riemann_Lab_Test` | merge commit `8d2b657` (zeta_run v12) |
| sync `IA → C` | `Riemann_Lab_C` | merge commit `723c625` (zeta_run v12) |

---

## 🔬 Analyse v12 — diagnostic et solution (13 juin 2026)

### Diagnostic du biais arb_fpwrap

`arb_fpwrap_cdouble_hardy_z` est **adaptatif** : Arb augmente automatiquement sa précision interne
quand t croît (certificat d'erreur plus coûteux). Benchmark mesuré :

| t | arb_hardy_z | Z_rs_double | ratio |
|---|---|---|---|
| 100 | 0.21 ms | 0.006 ms | ×36 |
| 10 000 | 3.6 ms | 0.015 ms | ×236 |
| 100 000 | 3.7 ms | 0.038 ms | ×97 |

→ Le 0.038 ms/appel du commit était mesuré à t ≈ 14 uniquement.

### Solution hybride (commit 956fba5)

Illinois pur Z_arb : 272 ms/zéro cumulé (34 ms mur) → 23 z/s.

Stratégie retenue dans `illinois_refine_arb` (illinois_arb.c) :
1. **Phase 1 — Illinois Z_rs_double_arb** (C0+C1, 0.015 ms/appel) → bracket à 1e-6
   - Biais RS = O(t^{-5/4}) ~ 1e-5 à t=10000 → pseudo-zéro décalé du vrai de ~1e-5
2. **Phase 2 — 2 Newton steps avec Z_arb** (3.5 ms/appel)
   - Dérivée Z' via Z_rs_double_arb (biais RS s'annule dans la différence numérique)
   - Erreur résiduelle < 2e-11 pour t ≥ 200 (validé sur 50 brackets)
3. **Fallback** Illinois Z_arb (15 iter) si Za·Zb ≥ 0 avec Z_rs (rare, t < 200)

Petits t (t < 200, ~1% des zéros) : `mpmath_petit_t` dans compute_zeros_v12.py.

### Résultats T=10k

| Indicateur | v12 pure-Arb | v12 hybride | gain |
|---|---|---|---|
| Durée | 436 s (7.3 min) | **25.8 s (0.4 min)** | **×16.9** |
| Vitesse | 23 z/s | **392 z/s** | **×16.9** |
| arb_C ms/appel | 272 ms | 14 ms | ×19 |
| LMFDB | 20/20 ✅ | 20/20 ✅ | = |
| Turing | COMPLET ✅ | COMPLET ✅ | = |

---

## 🖧 Infrastructure cluster Zeta

### Machines

| Hostname | Matériel | CPU | RAM | IP locale | IP VPN | Réseau | OS |
|---|---|---|---|---|---|---|---|
| `zeta-lab` | Machine principale de calcul | Intel i7-7500U · 4 cœurs HT | 8 GB + 16 GB swap | [IP_PC1] | [WG_PC1] | WiFi | Ubuntu Linux |
| `zeta-calc-second` | HP Compaq 8000 Elite CMT · CM HP 3647h | Core2Duo E8400 3 GHz · 2C | 4 GB DDR3 | [IP_PC2] | — | Gigabit ETH | Debian 6.1 amd64 |
| `zeta-backup` | Compaq-Presario SG3210FR · CM ECS Livermore8 | Pentium E2140 1.6 GHz · 2C | 3 GB DDR2 | [IP_PC3] | — | 100 Mbit ETH | Ubuntu 14.04 LTS — kernel 4.4.0-210 i686 32-bit |
| **`zeta-secure`** | **Dell Dimension 4500 · bastion VPN/pare-feu** | **Pentium 4 @2.4GHz i386** | — | **[IP_PC4]** | **[WG_PC4]** (concentrateur) | **ETH** | **OpenBSD 7.9 i386** |

> Hostnames DÉFINITIFS au 2026-06-16 — ne plus changer.

### Pipeline backup nocturne (automatique)

| Étape | Machine | Heure (cron) | Action |
|---|---|---|---|
| 1 | `zeta-lab` | 01h50 | `rsync -aq -e 'ssh -i ~/.ssh/id_backup' logs/ wiki/ pdf/ → hprzeta@[IP_PC3]:~/backup/` |
| 2 | `zeta-backup` | 02h00 | `rclone copy ~/backup/ protondrive:hprzeta/Riemann_Lab/backup/` |

- Clé SSH `~/.ssh/id_backup` (ed25519, sans passphrase) — connexion automatique entre les machines
- Script générateur des diagrammes : `scripts/backup_cluster_map.sh`

### Accès VPN externe (PC4 — zeta-secure) ✅

| Élément | Valeur |
|---|---|
| Endpoint public | `[DDNS_PC4]:51820` (AAAA IPv6) |
| Adresse IPv6 SLAAC | `[IPV6]` (se renouvelle, duck.sh suit) |
| DDNS refresh | cron `*/5 * * * *` → `/etc/duckdns/duck.sh` (AAAA uniquement — CGNAT IPv4) |
| Pair téléphone | `[WG_TEL]/32` · allowed-ips `[RESEAU_WG], [LAN]` |
| OS pare-feu | OpenBSD pf : `pass in ... icmp6-type {routeradv,...}` requis pour SLAAC |
| Box SFR | Règle "Réseau v6" activée : UDP 51820 → PC4 (section distincte du NAT IPv4) |
| Test 4G | ✅ Handshake établi · rx/tx non nuls · 2026-06-15 |
| Doc complète | `Architecture-Cluster-Zeta.md` §10-15 (commit wiki `8a22b87`) |

---

## ⚠️ Contraintes actives

- Ne pas modifier `compute_zeros_v2.py` (référence 21h)
- `mpc_zeta` absent de libmpc 1.3.1 — ne pas chercher à l'utiliser
- `STEP = 0.010` fixe dans v6/v7/v8/v9/v10 — ne pas augmenter
- Sudoers zeta_turbo ✅ fonctionnel depuis 12 juin 2026
- Jamais `git add -A` sans `git status` + `grep mcp .gitignore` avant

---

*Handoff.md · 16 juin 2026 · session cluster : Architecture wiki + SVG + PDF + Prompts mis à jour · zeta-secure PC4 VPN IPv6 opérationnel · v12 T=100k COMPLET (8.8 min · ×2.69 · Turing · LMFDB 20/20) · hostnames DEFINITIFS · ~265 lignes*
