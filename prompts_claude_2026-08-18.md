# Prompts de session — Claude Code, 18 août 2026

> **Fichier :** prompts\_claude\_2026-08-18.md · **Dossier :** wiki racine
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-08-18

> 🧭 **Rôle de ce document.** Recueil des prompts effectivement employés pendant la session
> du 18/08/2026 (incident PC1 + investigation du déficit). Les sections 1 à 3 sont des
> **gabarits réutilisables** ; les sections 4 à 8 sont l'historique de l'investigation,
> conservé pour la traçabilité du raisonnement.
>
> **Règle transversale, présente dans tous les prompts :** la ligne
> *« ARRÊTE-TOI et attends mon accord »*. Sans elle, Claude Code enchaîne spontanément
> sur l'action suivante — y compris relancer un run de 21 h.

---

## 1. Gabarit — Point projet standard

```
POINT PROJET

Contexte : projet Riemann_Lab, cluster Zeta (PC1 zeta-lab orchestrateur).
Tu es en début de session, tu ne sais rien de l'état courant.

Fais dans cet ordre, SANS rien exécuter d'autre et SANS modifier de fichier :

1. Affiche le bloc PROMPT_REPRISE de ~/riemann_handoff/Handoff.md
2. Donne un résumé en 3 lignes maximum :
   - Objectif 1 (pipeline) : version en prod, dernier run, état
   - Objectif 2 (RAG/BrainVault) : état du vault
   - Infra : branches/commit courant, anomalie éventuelle
3. Liste les 3 prochaines actions par ordre de priorité
4. Signale tout écart entre Handoff.md, JOURNAL et l'état réel du disque

Puis ARRÊTE-TOI et attends mon accord avant toute exécution.
Réponds en français, format court, commandes copiables, en précisant
la machine cible pour chaque commande.
```

---

## 2. Gabarit — Point projet après incident

```
POINT PROJET + POST-MORTEM

Incident : [machine] retrouvée éteinte le [date] alors qu'un run était en cours.
[Nature de l'arrêt : propre / brutal — enregistrement wtmp présent ou non]
[État du journal systemd : persistant / volatil]

Fais dans cet ordre, sans rien relancer :

1. Localise le vrai chemin du projet et de l'utilisateur cluster
   (attention : plusieurs comptes peuvent exister sur cette machine)
2. Trouve le dernier CSV et le dernier log du run interrompu
   (chercher aussi dans /mnt/data), donne mtime + nombre de lignes
   + dernier t atteint
3. Croise avec Handoff.md : quel run était lancé, avec quelle version,
   sur quel intervalle de T
4. Conclus : combien d'heures de calcul perdues, et quel est
   l'intervalle exact de reprise
5. Propose (sans l'appliquer) le durcissement anti-incident :
   journal persistant, systemd-inhibit, découpage en tranches

Puis ARRÊTE-TOI. Réponds en français, court, commandes copiables.
```

---

## 3. Gabarit — Reprise après perte de session

Utilisé après un `Ctrl+Z` suivi de la fermeture de VS Code. **Le contexte doit être
réinjecté intégralement** : Claude Code ne se souvient de rien.

```
REPRISE DE SESSION APRÈS PERTE — Riemann_Lab / PC1 (zeta-lab)

Session interrompue. Tu ne te souviens de rien. Voici l'état établi,
ne le redécouvre pas.

═══ CE QUI S'EST PASSÉ ═══
[faits datés, chiffrés, avec chemins de logs et numéros de commit]

═══ OÙ ON EN ÉTAIT EXACTEMENT ═══
[dernier point d'arrêt, blocage éventuel]

═══ CE QUE JE TE DEMANDE MAINTENANT ═══
ÉTAPE 0 — POINT PROJET (+ écarts Handoff / JOURNAL / disque / git)
ÉTAPE 1..n — [actions, une par bloc]

RÈGLES
- ARRÊTE-TOI après chaque étape, attends mon accord.
- NE RELANCE PAS le T=5M.
- Distingue : ce que le code PROUVE / ce que le test MESURE / ce que tu CONJECTURES.
- Jamais git add -A, commits atomiques, Handoff.md jamais poussé.
- Français, court, commandes copiables, machine cible précisée.
```

> ⚠️ **Leçon du 18/08.** Ce gabarit a produit un **faux état** : il annonçait le Bloc A
> « à préparer sans appliquer » alors que les commits `2f2047a` et `a391beb` existaient déjà.
> Claude Code l'a détecté seul en lisant `git log`. **Toujours faire vérifier l'état réel
> du dépôt avant d'affirmer où on en est** — d'où l'ÉTAPE 0 obligatoire.

---

## 4. Blocs correctifs A / B / C

```
Trois blocs à traiter, dans cet ordre.

═══ BLOC A — PERSISTANCE (bloquant) ═══
A1. Séparer la persistance en 2 temps : CSV_PRINCIPAL écrit IMMÉDIATEMENT
    à la fin du run principal, AVANT tout appel à rescan_segments_deficit().
    Le run principal doit être un livrable autonome.
A2. Checkpoint par worker : Pool.imap_unordered au lieu de Pool.map,
    chaque worker écrit son CSV partiel dès sa propre fin.
A3. Flag --skip-rescan.

═══ BLOC B — FIABILITÉ MACHINE (bloquant) ═══
B1. Journal systemd persistant.
B2. apt/history.log (MAJ kernel ?), smartctl -a, upower, dmesg.
    Question : la machine est-elle fiable pour un run de 21 h, oui ou non ?
    Si tu ne peux pas trancher, dis-le.
B3. Wrapper systemd-inhibit dans zeta_run.sh.

═══ BLOC C — ANOMALIE DE DÉFICIT (investigation) ═══
C1. Que contrôle RÉELLEMENT le paramètre suspect dans chaque version ?
C2. Hypothèse à réfuter ou confirmer : [formulée explicitement].
C3. Test empirique le moins coûteux qui puisse trancher.

Distingue : ce que le code PROUVE / ce que le test MESURE / ce que tu CONJECTURES.
```

---

## 5. Prompt — Annulation d'un test et redirection

Moment charnière de la session : un test à 4 h était sur le point d'être lancé pour
tester une hypothèse déjà réfutée.

```
Le test T=1M est annulé, voici pourquoi et par quoi je le remplace.

RAISONNEMENT
v15 ≡ v16 bit-à-bit à T=100k. Donc l'écart 177 vs 96 n'oppose PAS ces deux
versions : il oppose v13 (MARGE=2.0) à v16 (MARGE=10.0). Comparer v15/v16
à T=1M testerait une hypothèse déjà réfutée, pour 4 h.

AVANT TOUT — question de code, réponds sans rien lancer :
Que fait EXACTEMENT MARGE_SECURITE ? Modifie-t-elle (a) les bornes des
segments, (b) le nombre de termes Riemann-Siegel, (c) la précision
d'évaluation, (d) autre chose ? Cette valeur décale-t-elle la PHASE de
la grille, ou change-t-elle sa DENSITÉ ?
Compare avec la définition dans v13. Mêmes unités ? Même point d'application ?
Si le sens du paramètre a changé entre v13 et v16, « 10.0 est plus prudent
que 3.0 » est peut-être faux, et tout le mystère tombe.

TEST A/B (après ta réponse, sur mon accord)
Deux runs identiques, seule la marge change. Compare les CSV zéro par zéro.
Vérifie mon estimation de coût avant de lancer.
```

> ✅ **Ce que ce prompt a produit.** Une correction factuelle immédiate : v13 utilisait
> `MARGE=2.0`, pas `3.0` (commit `a0e6e41` fait foi). Et une correction de mon estimation
> de coût : 3,2–3,5 h au lieu de 2 h, parce que le coût de détection scale en $1/\text{STEP}$.

---

## 6. Prompt — Clôture d'une piste par le calcul

```
On arrête les A/B sur MARGE_SECURITE : deux fenêtres, 431 837 zéros,
0 différence, y compris sur la zone du 02/08. Le paramètre est innocenté.

CALCUL QUI FERME DÉFINITIVEMENT LA PISTE RÉSOLUTION
M ≈ (π²·STEP³)/(9·(2π)⁴) · ∫L(t)⁴dt,  L(t)=ln(t/2π),  ∫ ≈ 1,298e11 sur [14, 5M]
- STEP = 0,000314 (v16, MARGE=10) → M ≈ 0,003 zéro
- STEP = 0,00157  (v13, MARGE=2)  → M ≈ 0,35 zéro
Observé : 177 et 96. Conclusion : NI les 177 NI les 96 ne sont des zéros
manqués par la grille. Corollaire : l'explication « paires de zéros proches
dont les signes se compensent » inscrite au JOURNAL depuis v13 est FAUSSE.

CE QUE JE DEMANDE — LECTURE DE CODE, AUCUN CALCUL
1. Ligne exacte qui calcule STEP. Constant ou recalculé par segment ?
2. Formule de N_ATTENDU, ligne à l'appui. θ(T)/π+1 ? Combien de termes ?
   Le « +1 » est-il ajouté une fois, ou une fois PAR SEGMENT ?
3. Bornes de segments : [a,b[ ou [a,b] ? Zéro en frontière compté 0, 1 ou 2 fois ?
   Déduplication à la fusion, sur quel critère de tolérance ?
4. Tableau : segment | bornes | zéros trouvés | déficit | déficit/zéros.
   La courbe suit-elle L(t)³ (facteur 1,6 prédit), ou y a-t-il un PLANCHER
   CONSTANT par segment ? Un plancher signerait un artefact de comptage.
5. Le run était-il déclaré COMPLET par Turing-Backlund ? Si Turing dit COMPLET
   pendant que le compteur annonce 177 manquants, c'est N_ATTENDU qui est faux.
6. git diff v13 vs v16 restreint au comptage/segmentation/fusion.
   Ignore la détection (déjà prouvée identique).
```

> ✅ **Ce que ce prompt a produit.** Le résultat le plus important de la session :
> deux formules d'attendu distinctes et incompatibles, et `valider_turing()` jamais
> atteinte pour le run v16 (0 occurrence dans 563 953 lignes de log).

---

## 7. Prompt — Validation d'un brouillon avant insertion

```
N'insère pas encore — la correction est bonne mais il lui manque le fait
le plus important, que tu viens toi-même de prouver.

[rappel du fait manquant]

TEST DÉCISIF, COÛT ~0 (à faire AVANT d'insérer)
[test qui utilise des données déjà en main]

ORDRE : test → puis on ajuste la correction avec le résultat → puis insertion.
Ne commite rien avant.
```

---

## 8. Prompts courts de pilotage

```
Priorité 3, go
Réduis la fenêtre à [4 900 000, 5 000 000] et lance
Lance MARGE=10.0 dès que le premier est fini
Refais le test en incluant T≈4 860 000
Compare les deux CSV zéro à zéro une fois fini
Insère-le dans JOURNAL.md, puis lance le test sur segments 0-1
Statut du run ? / Combien de temps il reste / Préviens-moi quand c'est fini
```

---

## 9. Leçons de la session sur la conduite des prompts

1. **Toujours faire chiffrer avant de lancer.** L'estimation « ~1 h par run » était fausse
   d'un facteur 2 ; Claude Code l'a corrigée en lisant les débits réels des logs. Le coût
   de détection scale en $1/\text{STEP}$, indépendamment du nombre de zéros trouvés.
2. **Un test A/B ne vaut que si la fenêtre est discriminante.** La première fenêtre
   $[4{,}9\text{M}; 5\text{M}]$ avait $s_{\min} = 0{,}0248$, soit 79 fois le pas testé :
   aucune grille n'y était en danger, le résultat identique était garanti d'avance.
   **Vérifier $s_{\min}$ de la fenêtre avant de lancer un test de résolution.**
3. **Demander la lecture de code avant le calcul.** Les six questions de la section 6 ont
   coûté 5 minutes et ont apporté plus que 5 h de runs A/B.
4. **Exiger la distinction PROUVÉ / MESURÉ / CONJECTURE** à chaque réponse. C'est ce qui a
   permis de détecter que le « 177 » n'était pas un verdict mais une estimation non validée.
5. **Lancer Claude Code dans `tmux`**, jamais dans le terminal intégré VS Code :
   `tmux new -s claude`, détacher par `Ctrl+B` puis `D`. Une session perdue = tout le
   contexte à réinjecter à la main.
6. **Ne jamais faire `Ctrl+Z`** : cela suspend le process. Récupération par `fg`
   immédiatement, dans le **même** terminal ; une fois le terminal fermé, c'est perdu.

---

## Voir aussi

- [[analyse\_math\_deficit\_2026-08-18]] — démonstrations mathématiques associées
- [[Bonnes-Pratiques-Claude-Code]] — gestion du contexte et des tokens
- [[JOURNAL]] — entrées du 2026-08-18

---
*prompts\_claude\_2026-08-18.md · wiki racine · branche master · hprzeta · MAJ 2026-08-18 · 263 lignes*
