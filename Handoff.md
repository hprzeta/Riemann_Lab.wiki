# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> Mis à jour : **17 juin 2026 (nuit) — 2 bugs corrigés (dérive scan_arb.c + partitionnement T_MIN≠0), run #4 toujours INCOMPLET (5 manquants) — bug #2 (phase de grille) toujours non résolu**
> + **22 juin 2026 — tâche système parallèle terminée** (SSD vault RAG, branche `Riemann_Lab_Test`)
> + **23 juin 2026 — incident Emergency Mode résolu** (fstab bloquant sur PC1) — voir section dédiée juste ci-dessous
> + **23 juin 2026 (suite) — localisation des 5 manquants T=500k abandonnée (3 méthodes testées sans succès), run #4 accepté comme référence officielle**
> + **23 juin 2026 (suite 2) — `zeta_sync_pc2.sh` créé (commit `23a79b7`) — non testé, PC2 injoignable**
> + **23-24 juin 2026 (soir/nuit) — 4 tentatives de levée des 5 manquants T=500k (#5 à #7), aucune ne bat le run #4 — arrêt du tâtonnement décidé par hprzeta, run #4 confirmé référence officielle**
> + **27 juin 2026 — rescan ciblé implémenté dans v13 + run T=5 000 000 lancé (~8.6h)**

---

## 📍 REPRENDRE ICI — Run T=5 000 000 EN COURS (27/06/2026)

**Run lancé le 27/06/2026, durée estimée ~8.6h (fin estimée : 28/06 matin).**

### Feature implémentée : rescan ciblé par déficit (`rescan_segments_deficit`)

Ajoutée dans `compute_zeros_v13.py` (branche `Riemann_Lab_C`, non commité — à committer après validation du run).

**Principe :**
Après le run principal (8 workers), pour chaque segment worker compare `n_trouvés` à
`N(t_hi) - N(t_lo)`. Tout segment en déficit est re-scanné avec `STEP/2` via un
`multiprocessing.Pool` parallèle (un worker par segment en déficit). Les zéros bruts
du rescan sont fusionnés avec `dedupliquer()` avant la validation Turing finale.

**Détail technique :**
- `calculer_zeros_v13()` retourne désormais `(zeros, stats, profil, segments)` — 4-tuple
- `rescan_segments_deficit(zeros, segments, T_MAX, step)` — Section 3b dans le fichier
- Rescan uniquement en mode local (`_cli.t_min is None`) — pas en mode distribué
- `ecrire_log()` : nouveau paramètre `rapport_rescan=None` — section [7] dans le log
- MARGE_SECURITE revertée à **2.0** (était 3.0 dans le working copy — revert effectué)

**Validé sur T=1000 :** Turing COMPLET ✅, LMFDB 20/20 ✅, rescan parallèle 0.2s.

**Paramètres du run T=5 000 000 :**
```
T_MAX          = 5 000 000
STEP           ≈ 0.001571  (adaptatif — ×2.8 plus fin qu'à T=500k)
MARGE_SECURITE = 2.0
N_WORKERS      = 8  (PC1 uniquement — pas distribué)
N(T) attendus  ≈ 10 016 473 zéros
Mode           : interactif local (rescan ciblé actif)
```

**Commandes de suivi :**
```bash
tail -f logs/run_v13_T5M_*.log          # log en temps réel
grep "RESCAN\|Turing\|COMPLET\|manquant" logs/run_v13_T5M_*.log   # résumé rapide
```

### Actions à effectuer à la fin du run

1. **Si Turing COMPLET (10 016 473/10 016 473) :**
   ```bash
   sudo scripts/zeta_turbo_off.sh
   git add scripts/zeta_distribute.py src/calculs/optimisation/compute_zeros_v13.py
   git commit -m "feat(v13): rescan ciblé par déficit (STEP/2, parallèle) + revert MARGE=2.0"
   git push origin Riemann_Lab_C
   # puis sync 4 branches
   ```
2. **Si encore des manquants :** lire le log section [7] RESCAN CIBLÉ — nombre de segments
   rescannés et zéros récupérés ; décider de la prochaine piste.
3. **Turbo off obligatoire** même si le run échoue :
   ```bash
   sudo scripts/zeta_turbo_off.sh
   ```

---

## 📍 REPRENDRE ICI — Instrumentation brackets opérationnelle (26/06/2026)

**Session du 26 juin 2026 — 2 tâches accomplies :**

### Tâche 2 — `zeta_sync_pc2.sh` validé (PC2 accessible ✅)
Fix : `ldconfig` absent du PATH SSH de PC2 → remplacé par `PATH=/sbin:/usr/sbin:$PATH ldconfig`.
Les 3 `.so` compilent maintenant sans erreur sur PC2 :
- `scan_arb.so` recompilé (26/06 14:29) ✅
- `illinois_mpfr.so` à jour ✅
- `illinois_arb.so` recompilé (26/06 14:49, libflint-arb.so.2 via ldconfig) ✅

### Tâche 1 — Instrumentation brackets : `ZETA_DEBUG_BRACKETS` (commit `7914fa3`)

**Pourquoi :** les 5 zéros manquants du run #4 (T=500000) sont structurellement
invisibles en post-hoc. La seule voie est de logger directement pendant un run réel.

**Ce qui a été ajouté :**
- `scan_arb.c` : `scan_set_debug_log(path)` + `scan_close_debug_log()` — chaque
  bracket `[a,b]` détecté écrit `BRACKET t_a t_b Z(a) Z(b)` dans le log
- `illinois_arb.c` : `arb_set_debug_log(path)` + `arb_close_debug_log()` — 3 événements
  loggés : `REJECT` (rejet silencieux fa·fb ≥ 0), `FALLBACK_ZRS` (Z_rs désaccord avec
  fa/fb), `NEWTON_FINAL` (résidu Z final + delta Newton)
- `scan_arb_wrapper.py` : `scan_enable_debug_log(path)` / `scan_disable_debug_log()`
- `compute_zeros_v13.py` : activation via env var `ZETA_DEBUG_BRACKETS=<répertoire>`,
  post-fork par worker, sans race condition (chaque worker-fork a sa propre copie mémoire)

**Usage :**
```bash
# Activation : fichiers scan_wN.log + arb_wN.log dans le répertoire cible
export ZETA_DEBUG_BRACKETS=logs/debug_brackets_T500k
printf "500000\nO\n" | python src/calculs/optimisation/compute_zeros_v13.py
# Ou via distribute (PC1+PC2) — à vérifier que l'env var passe bien au subprocess PC2

# Analyser les rejets (REJECT = zéro potentiellement manqué)
grep REJECT logs/debug_brackets_T500k/arb_w*.log
grep FALLBACK_ZRS logs/debug_brackets_T500k/arb_w*.log
```

**Validé :** T=1000, Turing COMPLET, 16 fichiers log (scan_w0-7 + arb_w0-7), aucun REJECT.

### ✅ Runs debug T=500k effectués (26/06/2026) — CONCLUSION DÉFINITIVE

**Run debug #1 (MARGE=3.0) :** bug découvert — `max_brackets=100 000` figé causait une
troncature silencieuse (102k zeros/worker > 100k) → 16 107 manquants, chaque scan_wN.log
à exactement 100 000 lignes. Corrigé en commit `2b94b9f`.

**Run debug #2 (MARGE=2.0, fix max_brackets, ~35 min) :** 818 406/818 414 zéros (8 manquants).
LMFDB **20/20** ✅. Logs : **0 REJECT, 0 FALLBACK_ZRS** sur 818 406 appels illinois_refine_arb.
Brackets scan : 818 406 lignes (= zeros calculés, pas de troncature).

**Conclusion :** les N manquants sont **100 % des ratés du scan** Z_double — les deux points
d'échantillonnage autour de ces zéros tombent du même côté de Z(t). L'affinage illinois_refine_arb
est parfaitement fiable. La voie REJECT/FALLBACK est **définitivement éliminée**. 8 manquants
ici (vs 5 dans run #4) car frontières workers différentes = phase de grille différente.

---

## 📍 REPRENDRE ICI — Tâtonnement STEP/overlap T=500 000 arrêté, run #4 reste la référence

**Décision (hprzeta, 24/06) :** après 4 runs de tâtonnement sans amélioration, **arrêt
définitif pour ce soir**. Ne plus toucher `MARGE_SECURITE`/`OVERLAP_PIVOT` sans nouvelle
piste. Le run #4 (818409/818414, 5 manquants, 17/06, commit `8f755eb`) reste la **référence
officielle** du projet pour T=500000 — décision déjà actée le 23/06 après-midi, reconfirmée
ce soir après les essais infructueux.

**Branche courante :** `Riemann_Lab_C` — modifications **non commitées, à laisser en l'état**
(ne pas committer, la valeur `MARGE_SECURITE=3.0` n'est pas une amélioration validée) :
- `scripts/zeta_distribute.py` — Option B (`lancer_pivot_supplement()`, `fusionner_csv()`
  généralisée à N CSVs)
- `src/calculs/optimisation/compute_zeros_v13.py` — `MARGE_SECURITE` 2.0→3.0 (synchronisé
  sur PC2 par `scp` direct, à resynchroniser si jamais revert)

**Récapitulatif des 4 tentatives (détail complet : `JOURNAL.md` sessions 23/06 soir et
24/06) :**

| Run | Frontières workers | MARGE_SECURITE | Résultat |
|---|---|---|---|
| **#4 (référence officielle)** | originales | 2.0 | **5 manquants** |
| #5 | décalées (Option A — overlap avant partitionnement) | 2.0 | 8 manquants — pire |
| #6 | décalées (Option A) | 3.0 | 6 manquants — pire |
| #7 | originales (Option B — overlap après partitionnement) | 3.0 | 9 manquants — pire que tout |

**Pourquoi aucune piste n'a marché :**
1. **Trou de couverture au pivot PC1/PC2** (réel, diagnostiqué) — `zeta_distribute.py`
   n'avait aucun overlap à la frontière, contrairement à l'overlap interne `OVERLAP=0.5`
   entre workers d'une même machine. Mais le corriger en amont (Option A, run #5) perturbe
   en cascade les 7 autres frontières de chaque machine via `_partitionner_adaptatif()`
   (recherche binaire sur N(T) recalculée entièrement avec le nouveau T_MAX) → régression.
2. **Le corriger en aval (Option B, run #7)** restaure des frontières quasi identiques au
   run #4 (vérifié : PC1 764893 zéros vs 764897, écart de 4 seulement) — mais le résultat
   est tout de même pire (9 vs 5), parce que la seule variable encore différente
   (`MARGE_SECURITE` 3.0 vs 2.0) suffit à changer la grille d'échantillonnage et donc quelles
   paires de zéros proches sont détectées ou non.
3. **Conclusion :** `STEP` n'est **pas un paramètre monotone** — resserrer la marge ne
   garantit pas moins de manquants, parce que chaque valeur de STEP définit une grille
   entièrement différente (pas un raffinement de la précédente), et la détection d'une paire
   de zéros proches dépend de la phase exacte de cette grille, pas seulement de sa finesse.
   Tâtonner cette valeur à l'aveugle n'a pas de garantie de convergence.

**Prochaine action (si reprise un jour, pas de date prévue) :** instrumenter
`scan_arb.c`/`illinois_refine_arb` pour logger directement les brackets détectés/rejetés lors
d'un run réel sur T=500000 — seule voie qui permettrait de localiser les 5 manquants sans
deviner. Nécessite de modifier le code C (ajout de logs dans le scan et l'affinage), pas
juste ajuster des paramètres Python.

**Aucune action requise avant la prochaine session** — le projet est dans un état stable
(run #4 accepté, code expérimental non commité laissé en l'état pour référence si on reprend
ce fil plus tard).

---

## ✅ Session du 23 juin 2026 — Incident Emergency Mode résolu (fstab nofail)

**Contexte :** maintenance préventive sur PC1 (`riemann@zeta-lab`) suite à l'apparition d'un
écran **Emergency Mode** au démarrage Ubuntu, accompagné d'un bruit de disque inhabituel.
Boot normal possible ensuite via Ctrl+D → login.

**Cause racine identifiée :** une entrée `/etc/fstab` **bloquante** pour le SSD Micron 1100
(`/mnt/vault_rag`, mis en service le 22 juin) — systemd cherche l'UUID du SSD au boot, time
out, puis bascule en Emergency Mode. Le bruit de disque = le HDD système `sda` qui retry
pendant ce timeout de montage (pas un signe de défaillance du HDD lui-même).

**Diagnostic disque système `sda` (Seagate BarraCuda ST1000LM035-1RK172, 1 To) — sain :**
SMART overall **PASSED**, Reallocated/Pending/Uncorrectable = 0/0/0, 3 547 h d'usage
(~148 jours), 37 °C, self-test court complété sans erreur. Le HDD n'est pas en cause.

**Correction appliquée :** ajout de l'option `nofail` à la ligne `/etc/fstab` du SSD
`/mnt/vault_rag`, pour que systemd ne bloque plus le boot si ce point de montage non
critique est indisponible/lent à apparaître.

✅ **Rapport complété** : `Riemann_Lab.wiki/MAINTENANCE_2026-06-23.md` cite désormais la
ligne `fstab` exacte (`UUID=9476fad5-...  /mnt/vault_rag  ext4  defaults,noatime,nofail  0  2`,
confirmée présente sur PC1). Reste à valider : un test de reboot complet n'a pas encore
été effectué depuis l'ajout de `nofail`.

---

## 📍 REPRENDRE ICI — Tâche système parallèle : préparation SSD vault RAG (Objectif 2)

**Branche :** `Riemann_Lab_Test` (tâche système — aucun commit sur cette branche, repo de code non concerné)

**Contexte :** SSD Micron 1100 256 Go réel (vérifié — modèle `Micron_1100_MTFDDAK256TBN`,
S/N `1702155DE7AA`) destiné au vault RAG/ChromaDB de l'Objectif 2 (agent IA autonome de
recherche mathématique). Disque récupéré avec 4 partitions résiduelles Windows (EFI, MSR,
BitLocker, RE) à effacer complètement et reformater en ext4 pleine disque.

**Diagnostic Phase 1 — terminé, disque sain :**
- Capacité confirmée 256 GB / 238,47 GiB — pas de fraude (contrairement à l'incident du SSD
  3,8 To rejeté précédemment sur ce projet, voir mémoire `project_ssd_pc1_anomalie`)
- `smartctl -i` → `Rotation Rate: Solid State Device` : confirme un vrai SSD (le
  `rotational=1` lu dans `/sys/block/sdb/queue/` était un faux positif, probablement lié au
  contrôleur/pont SATA, pas au disque)
- SMART santé globale **PASSED** — `Percent_Lifetime_Remain` 89 % restant, 1991 h d'usage,
  1002 cycles d'allumage : usure normale pour un disque d'occasion
- ⚠️ Anomalie mineure non bloquante : liaison SATA négociée à 1,5 Gb/s (max 6,0 Gb/s) +
  2 erreurs CRC UDMA → probablement câble/port, à vérifier si possible mais n'empêche pas
  la suite des opérations

**Phase 2 — effacement + reformatage : ✅ TERMINÉE (22 juin 2026).** Chaque commande
`sudo` destructive a été affichée par Claude, validée explicitement par hprzeta, puis
**exécutée par hprzeta lui-même dans son terminal** (le tool Bash de Claude Code n'a pas
de TTY pour `sudo` dans ce contexte) ; le résultat collé dans la conversation avant de
passer à l'étape suivante.

| Étape | Commande | État |
|---|---|---|
| 1. Démontage | (déjà démonté, vérifié via `lsblk -f`) | ✅ |
| 2. Effacement signatures | `sudo wipefs -a /dev/sdb` | ✅ confirmé (GPT primaire + secours + PMBR effacés) |
| 3. Table GPT propre | `sudo parted /dev/sdb mklabel gpt` | ✅ confirmé via `parted print` |
| 4. Partition unique pleine disque | `sudo parted /dev/sdb mkpart primary ext4 0% 100%` | ✅ confirmé (`sdb1` visible dans `lsblk -f`) |
| 5. Formatage ext4 | `sudo mkfs.ext4 -i 8192 -m 1 -L vault_rag /dev/sdb1` | ✅ UUID `9476fad5-8512-4e0d-8cd4-50c9acae01c2`, 31 260 672 inodes |
| 6. Montage + fstab | `/mnt/vault_rag`, UUID, ligne fstab `defaults,noatime` | ✅ confirmé via `findmnt` (`rw,noatime`) |
| 7. Permissions + arborescence | `chown riemann:riemann` + `mkdir {chromadb,corpus,llamaindex_cache,agent_logs}` | ✅ |
| 8. STACK.md (wiki, branche `master`) | référence SSD + point de montage + usage + date de mise en service | ✅ section « Stockage — vault RAG (Objectif 2) » ajoutée |

**Point notable pendant la procédure :** `blkid /dev/sdb1` (sans option) a affiché à tort
`TYPE="vfat"` après le formatage ext4 réussi — résidu d'un **cache blkid périmé**, pas un
vrai problème. Confirmé propre par `wipefs /dev/sdb1` (signature unique : ext4) et
`blkid -p /dev/sdb1` (sondage direct, sans cache) → `TYPE="ext4"`. Ne pas se fier à un
`blkid` simple juste après un reformatage si le résultat semble incohérent — toujours
revérifier avec `-p` ou `wipefs` avant de s'inquiéter.

**Tâche terminée.** Vault RAG disponible sur `/mnt/vault_rag`, prêt pour l'installation
de ChromaDB/LlamaIndex (Objectif 2 — agent IA autonome).

**Suite (même soirée) — correction du rapport de clonage + régénération PDF :** un prompt
externe avait mal attribué la configuration du vault RAG au « Samsung 500 Go » (disque réel
= clone Kali bootable, sans rapport). Corrigé dans `pdf/clone/rapport_clonage_zeta.md`
(branche `Riemann_Lab_IA`, commit `a6a6cda`) : tableau §2 + nouvelle section **§11 Phase F**
documentant le vrai disque (Micron 1100). PDF régénéré (commit `93ad97a`) via **WeasyPrint,
désormais installé dans `zeta_env`** (`pip install weasyprint markdown`).

⚠️ **Piège WeasyPrint découvert :** la pile CSS `font-family: "DejaVu Sans", "Noto Color
Emoji", sans-serif` sur le `body` fait disparaître **tous les chiffres** du document rendu
(Noto Color Emoji avale les glyphes numériques). Ne jamais lister une police emoji explicite
dans la `font-family` du texte courant — laisser le fallback fontconfig automatique gérer les
emojis. Script de génération réutilisable : `pdf/clone/generate_pdf.py` (CSS correct inclus).

---

## ✅ Session du 23 juin 2026 (suite) — Diagnostic 5 manquants T=500k : abandonné, run #4 accepté comme référence

**Branche courante :** `Riemann_Lab_C` — commit `8f755eb` (poussé)

**Tâche 1 (« identifier les 5 t exacts manquants ») — DÉPRIORISÉE, décision hprzeta.**
3 méthodes indépendantes testées sur le CSV fusionné `calculs/v13_distribue_T500000_20260617_213126/`
(818 409 zéros, 818 414 attendus) :

1. **Analyse statistique des écarts** entre zéros consécutifs (top 150 écarts/ratio les plus
   anormaux sur toute la plage `[65, 500000]`, vérification du signe de `Z(t)` en 9 points
   internes, dps=25) → **0 suspect**. Aucun écart anormal ne cache un changement de signe.
2. **Scan indépendant à phase de grille décalée** — re-scan complet `[65, 500000]` avec
   `scan_arb` (STEP global identique, mais grille ancrée à `T_START=65` au lieu des bornes
   de worker du run original) : 818 401 brackets trouvés, **0 candidat sans correspondance**
   (tolérance 0.05) avec les zéros déjà calculés. La grille décalée retrouve essentiellement
   le même ensemble — l'hypothèse « zéro détectable à une autre phase » ne tient pas.
3. **Bisection sur N_exact(T)** (delta = compte exact − compte calculé) : 4 candidats trouvés
   par bisection fine, **tous des faux positifs** vérifiés un par un — écarts réels normaux
   (ratio 0.45 à 1.35) et aucun changement de signe `Z(t)` entre les zéros encadrants. Le
   delta oscille car `S(T)` franchit des seuils de demi-entier de façon générique,
   indépendamment de toute absence réelle de zéro — cette méthode ne peut pas distinguer un
   vrai manquant d'un artefact d'arrondi.

**Conclusion :** le déficit de 5 (delta à T_max stable sur 5 réglages dps/n_sigma différents,
donc réel) est confirmé, mais **ces 5 zéros sont structurellement invisibles** dans les
données déjà calculées — aucune des 3 méthodes post-hoc ne peut les localiser. Pointe vers un
bug dans le pipeline de calcul lui-même (rejet silencieux dans `illinois_refine_arb` ou
limite de précision `Z_double` C0+C1, pas un problème de phase de grille au sens scan). Seule
voie restante : instrumenter `scan_arb.c`/`illinois_refine_arb` pour logger les brackets
rejetés lors d'un futur run réel — pas une analyse a posteriori.

**Décision (tâche 2 du tableau « reste à faire ») :** le run #4 (818 409/818 414, **99,9994 %
complet**) est accepté comme **référence officielle T=500 000** — pas de re-run (calcul
déterministe, reproduirait le même résultat à l'identique). Turing reste techniquement
INCOMPLET mais le déficit est documenté et accepté comme limitation connue.

**✅ Tâche 3 — `zeta_sync_pc2.sh` créé (commit `23a79b7`, `Riemann_Lab_C`, poussé).**
PC2 (`zeta-calc-second`) n'est PAS un dépôt git (pas de `.git`, `git` absent du PATH) ; le
code y était synchronisé manuellement par scp, sans script dédié — source des versions
obsolètes constatées le 17/06. Le script automatise : vérification connectivité → `rsync`
des sources Python (`src/calculs/optimisation/*.py`) et C (`c_modules/*.c,*.h,Makefile`,
**jamais les `.so`**, architectures différentes) → recompilation sur PC2 lui-même de
`scan_arb.so`, `illinois_mpfr.so` et `illinois_arb.so` (ce dernier détecte automatiquement
le chemin système `libflint-arb.so.2` via `ldconfig`, différent du chemin python-flint
utilisé sur PC1).

⚠️ **Non testé en conditions réelles** : PC2 ([IP_PC2]) injoignable au moment de
l'écriture (« No route to host » — éteint ou hors réseau). **À valider à la prochaine
connexion PC2** : lancer `scripts/zeta_sync_pc2.sh` et vérifier que les 3 `.so` compilent
sans erreur (en particulier la détection `ldconfig` de `libflint-arb`).

**Lancement (alias autonome, créé session 17/06) :**
```bash
zeta-distribute 500000          # turbo + dashboard tmux + run nohup détaché
zeta-progress                   # s'attacher au dashboard live
zeta-pid                        # PID du run actif
zeta-log                        # suivre le log (bloquant, Ctrl+C pour sortir)
```
Détail script : `scripts/zeta_distribute_run.sh` · doc : `Guide-Linux-Commandes.md` §17.

**Commande de reprise générale (PC1) :**
```bash
cd ~/projet_zeta
source zeta_env/bin/activate
zeta-cluster    # tmux session 4 panneaux
```

---

## ✅ Session du 17 juin 2026 (nuit) — 2 bugs corrigés + run #4

**Contexte :** coupure de courant pendant la session précédente, en plein test d'un correctif
de dérive cumulative dans `scan_arb.c`. À la reprise, les logs de test (`test_scan_fix_worker6/7.log`)
montraient des résultats incompréhensibles (0/20 LMFDB, ~600k manquants) — diagnostic révélé
**deux causes distinctes, l'une bénigne (LMFDB sans rapport à T élevé), l'autre un vrai bug**.

**Bug A — dérive cumulative `scan_arb.c` (déjà en cours de correction avant la coupure) :**
remplace l'accumulation `t += step` par un recalcul exact `t = t_min + k·step`. Sur un long
segment, l'arrondi cumulé de `t += step` peut dériver jusqu'à ~2e-4, suffisant pour décaler la
grille et manquer un zéro.

**Bug B — `_partitionner_adaptatif()` cassé pour T_MIN ≠ 0 (découvert ce soir) :**
`compute_zeros_v13.py` calculait les cibles de répartition par worker comme `i × N(T_MAX)/W`
— une cible **absolue depuis T=0**, alors que la recherche binaire cherche le `t` correspondant
dans `[T_MIN, T_MAX]`. Si `T_MIN` est grand (sous-segment, ou run PC2 d'un run distribué dont le
pivot est élevé), presque toutes les cibles sont déjà inférieures à `N(T_MIN)` → la recherche
binaire s'effondre vers `T_MIN` pour tous les workers sauf le dernier, qui traite alors **tout
l'intervalle seul**. Concrètement : sur les 2 segments de test, 7 workers sur 8 recevaient un
intervalle de largeur 0.5 et 1 seul faisait tout le travail. **Ce bug touchait aussi PC2 dans
tous les runs distribués précédents** (PC2 reçoit toujours `[T_PIVOT, T_MAX]` avec T_PIVOT≠0).
Corrigé en rendant les cibles relatives à `N(T_MIN)`.

**Commit `8f755eb` (`Riemann_Lab_C`, poussé) — les deux fix.**

**Validation par rescan des 2 segments du run #2/#3 qui avait échoué :**
| Segment | Zéros | Avant (1 seul worker actif) | Après (8 workers réels) |
|---|---|---|---|
| `[361858.4, 416310.3]` | 95 613 (inchangé) | 7,89 min | **4,41 min** (×1,79) |
| `[416309.8, 470124.8]` | 95 610 (inchangé) | 7,89 min | **4,11 min** (×1,9) |

Comptages identiques avant/après → confirme que le bug B ne faussait pas les résultats,
seulement la parallélisation (gain ×1,8-1,9, cohérent avec 4 cœurs physiques / 8 process).

**Synchronisation PC2 :** code obsolète détecté (voir alerte ci-dessus dans REPRENDRE ICI),
`compute_zeros_v13.py` + `scan_arb.c` envoyés par scp, `scan_arb.so` recompilé sur PC2 via
`make scan_arb.so` (architecture différente de PC1, jamais copier le binaire).

**Run #4 — distribution complète T=500 000 relancée avec les 2 fix :**
| | Zéros | Durée (mur) |
|---|---|---|
| PC1 `[14, 470124.8]` | 764 897 | 35,36 min |
| PC2 `[470124.8, 500000]` | 53 512 | 35,36 min |
| **Fusion dédupliquée** | **818 409** | — |

**Turing global : ❌ INCOMPLET — 5 zéros manquants** (818 409 / 818 414 attendus). Vitesse
effective 385,8 z/s. Amélioration marginale vs run #3 (6 manquants → 5), mais **bug #2
(phase de grille, voir REPRENDRE ICI) toujours présent et non corrigé** — les 2 fix de ce
soir étaient réels mais ne sont pas la cause du problème persistant. Turbo correctement
désactivé en fin de run (`CPU governor → powersave` vérifié).

**Décision (hprzeta) :** arrêt de session, reprise demain. Aucune nouvelle piste tentée sur
le bug #2 ce soir au-delà de la mise à jour de l'hypothèse de travail.

---

## ⚠️ Suite (17 juin, soir) — run #3 IDENTIQUE au run #2 : bug DÉTERMINISTE, pas un aléa

**Run #2** (STEP corrigé, via nohup manuel) : ❌ KO — 7 zéros manquants (818 407/818 414).
**Run #3** (STEP corrigé, via le nouvel alias `zeta-distribute`) : ❌ KO — **résultat
strictement identique** : 818 407 zéros, mêmes checkpoints Turing exacts, **0 différence**
zéro par zéro avec le run #2 (vérifié par comparaison directe des deux CSV fusionnés).

**Conclusion révisée :** ce n'est **pas** un aléa de contention/thermique (hypothèse de la
session précédente, infirmée). Les **2 mêmes zéros** (t=387062.31486855 et
t=451627.48269273) manquent **systématiquement** dans le run complet à 8 workers, mais sont
retrouvés sans problème dans un rescan isolé sur une fenêtre étroite autour de chaque point.

**Piste retenue :** la différence entre les deux contextes est la **phase de la grille de
scan**. Le run complet calcule les points échantillonnés comme `t_min_worker + k·STEP` à
partir des bornes de segmentation par worker (ex. Worker 6 démarre à t=361858.4 pour couvrir
387062.31), alors qu'un rescan isolé démarre sa propre grille depuis le t_min de la fenêtre
de test (≈387000) — avec un STEP non entier (0.004559891...), ces deux grilles ne tombent
**pas sur les mêmes points exacts**. Comme l'écart autour de ces 2 zéros est **normal**
(~0,4–0,65, pas une paire serrée), un step ~0.0046 devrait mathématiquement toujours
détecter un changement de signe quelque part dans cet intervalle — sauf si le problème est
en aval du scan (validation/rejet de bracket dans `illinois_refine_arb`, précision Arb à un
point de grille particulier) plutôt qu'un vrai manque de résolution.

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
- **Les PDF de cadrage/rapports vivent dans `pdf/<sujet>/` sur la branche `Riemann_Lab_IA`**
  (ex. `pdf/clone/rapport_clonage_zeta.md`) — jamais dans une branche `ops/*` séparée ni dans
  `docs/` (réservé au site GitHub Pages). Vérifier avec
  `git ls-tree -r --name-only origin/<branche> | grep pdf` avant de supposer un chemin.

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

*Handoff.md · 17 juin 2026 (nuit) · bugs dérive+partitionnement corrigés (commit `8f755eb`) · **23 juin 2026 — tâche 1 (5 manquants T=500k) dépriorisée, run #4 accepté comme référence officielle · tâche 3 (`zeta_sync_pc2.sh`) créée, non testée (PC2 injoignable)** · **23-24 juin 2026 — 4 runs de tâtonnement STEP/overlap (#5 à #7), aucun ne bat run #4, arrêt décidé** · 515 lignes*
