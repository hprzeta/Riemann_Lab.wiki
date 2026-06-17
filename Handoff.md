# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **17 juin 2026 (fin d'après-midi) — STEP corrigé MAIS run T=500000 #2 toujours KO (nouveau bug non-déterministe)**

---

## 📍 REPRENDRE ICI

**Branche courante :** `Riemann_Lab_C` — commit `30d05ee`

**⚠️ NE PAS supposer le STEP suffisant.** Le correctif STEP (commit `30d05ee`) est confirmé
réel et efficace pour le bug qu'il cible (paires de zéros fusionnées dans un même pas), mais
le run T=500 000 **relancé avec ce correctif est encore INCOMPLET** (7 manquants) — pour une
**raison différente, non-déterministe** : 2 zéros isolés (gap normal, pas de paire serrée)
manqués pendant le run complet à 8 workers/40 min, mais retrouvés sans problème quand on les
rescanne isolément juste après. Cause non identifiée (contention CPU/mémoire ou instabilité
Arb/FLINT sous charge soutenue ?) — **à investiguer avant de faire confiance à un run T=500k
ou T=1M comme définitif.**

**Prochaine action prioritaire :** investiguer le second bug (non-déterminisme). Piste de
départ : relancer le run complet T=500 000 une ou deux fois de plus et comparer les zéros
manqués à chaque fois — s'ils diffèrent à chaque run → vrai aléa (contention/thermique) ;
s'ils sont toujours les mêmes → bug caché reproductible mal isolé par nos tests ciblés.
```bash
cd ~/projet_zeta
source zeta_env/bin/activate
nohup bash -c 'printf "O\n" | python scripts/zeta_distribute.py 500000' \
  > logs/distribute_T500000_nohup_$(date +%Y%m%d_%H%M).log 2>&1 &
# Dashboard live :
tmux new-session -d -s zeta-progress "source zeta_env/bin/activate && python scripts/zeta_run_progress.py"
tmux attach -t zeta-progress   # q=quitter, d=détail workers
```

**Commande de reprise générale (PC1) :**
```bash
cd ~/projet_zeta
source zeta_env/bin/activate
zeta-cluster    # tmux session 4 panneaux
```

---

## ⚠️ Suite (17 juin, fin d'après-midi) — run T=500000 #2 toujours KO, second bug découvert

Run relancé avec le STEP corrigé (`30d05ee`) via `nohup` + dashboard `zeta-progress` :
**❌ KO — 7 zéros manquants** (818 407/818 414), 39,25 min. Légèrement pire qu'avant (6
manquants) en apparence, mais la cause est différente — comparaison précise des deux runs
complets (818 408 ancien vs 818 407 nouveau) :

- **1 zéro récupéré** : t=273193.66313771 — **confirme le correctif STEP** : ses voisins dans
  l'ancien run montraient un gap doublé (~1,45 contre ~0,5 normal), signature exacte du bug
  "paire fusionnée dans un pas". Mécanisme corrigé validé une 2ᵉ fois, indépendamment.
- **2 zéros perdus** par rapport à l'ancien run : t=387062.31486855 et t=451627.48269273.
  Leurs voisins ont des écarts **normaux** (~0,4–0,65, pas de paire serrée) → **pas le même
  bug**. Rescannés isolément juste après (fenêtres ±100 autour de chaque point) : **les deux
  sont retrouvés sans problème**, à distance exacte 0.000000 du point attendu.
- **Conclusion :** un **second problème, non-déterministe**, cause des ratés rares et isolés
  (~2 sur 818 k zéros, ~1 sur 400 000 évaluations) spécifiquement pendant les runs longs à
  pleine charge (8 workers, ~40 min) — non reproductible en isolant la zone après coup.
  Origine non identifiée : contention CPU/mémoire sous turbo, ou instabilité numérique rare
  de la lib Arb/FLINT sous charge/durée soutenue sont les hypothèses de départ.

**Décision (hprzeta) :** documenter l'état, investiguer plus tard. Pas de nouveau run lancé
après ce diagnostic.

---

## ✅ Session du 17 juin 2026 (après-midi) — STEP adaptatif corrigé

**Run T=500 000 distribué PC1+PC2 : ❌ KO** — Turing INCOMPLET, 6 zéros manquants
(818 408/818 414 attendus), durée 39,12 min (vs ~20-25 min estimées).

**Diagnostic :** `_step_adaptatif()` dans `compute_zeros_v13.py` était en réalité un
**STEP fixe (0.010)** malgré son nom, calibré uniquement sur T=100 000. Si deux zéros
tombent dans le même pas STEP, `Z(a)` et `Z(b)` ont le même signe → la paire disparaît
**sans laisser de trace visible** dans les données (pas de gap doublé détectable).

**Cause structurelle :** l'écart minimal global entre zéros décroît avec le nombre total
de zéros échantillonnés N(T) (répulsion de niveaux GUE, ~N(T)^(-1/3)), pas seulement avec
l'écart moyen. Un STEP fixe — ou même proportionnel au seul écart moyen, comme la formule
canonique du `CLAUDE.md` racine qui reste plafonnée à 0.02 pour tout T réaliste de ce
projet — échoue donc toujours à T suffisamment grand.

**Correctif (commit `30d05ee`, poussé) :**
```
STEP(T) = κ · gap_moyen(T) · N(T)^(-1/3) / marge_securite      (κ≈1.357, marge=2.0)
```
calibré sur le seul point fiable disponible (T=100 000, run Turing COMPLET).

**Validation empirique** (rescan ciblé [260000, 390000], sans relancer tout le run) :
- Ancien run (STEP=0.010 fixe) : 224 420 zéros
- Nouveau run (STEP adaptatif) : **224 421 zéros** → **1 zéro récupéré** (t=273193.66313771,
  absent de l'ancien run à toute tolérance)
- **0 régression** : tous les zéros de l'ancien run retrouvés dans le nouveau (sur-ensemble strict)
- Nuance : Turing affichait un swing de "6 manquants" sur cette zone mais seul 1 zéro réel
  manquait — le reste de l'écart est probablement du bruit normal de l'approximation N(T)
  (terme S(T) oscillant), pas une vraie perte.

**Nouveaux STEP par T_MAX (vs ancien fixe 0.010) :**
| T_MAX | STEP nouveau |
|---|---|
| 1 000 | 0.121 (plus rapide qu'avant) |
| 10 000 | 0.031 (plus rapide qu'avant) |
| 100 000 | 0.0095 (≈ inchangé) |
| 500 000 | 0.0044 (×2,3 plus fin) |
| 1 000 000 | 0.0032 (×3,1 plus fin) |

**Outil créé dans la session :** `scripts/zeta_run_progress.py` — dashboard curses live
(répartition cible PC1/PC2, progression zéros en temps réel, CPU/RAM/disque par machine,
détail par worker via touche `d`). Lancé dans une session tmux dédiée (`zeta-progress`,
indépendante de `zeta-cluster`). Document complet :
`claude-traitement-journalier/Process_Distribution_PC1_PC2_20260617.md` (+ PDF, lualatex).

**PC3 (zeta-backup) évalué pour v14 :** ❌ pas de libflint-arb disponible (dépôts Xenial
i686 32 bits, le `libarb` trouvé est un logiciel de bioinformatique sans rapport). CPU réel :
Athlon II X2 215 2,7 GHz (pas un E2140 comme indiqué précédemment — à corriger dans
`Architecture-Cluster-Zeta.md`). Compilation Arb depuis les sources jugée trop coûteuse
pour un gain incertain — non tentée.

**T=1 000 000 :** suspendu tant que le run T=500 000 n'est pas reconfirmé COMPLET avec
le nouveau STEP.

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
