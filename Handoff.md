# Riemann_Lab — Handoff

> ⭐ **Lire en début de session.** État courant + prochaine action.
> Historique daté → `JOURNAL.md` · Outils/roadmap → `STACK.md`
> ⚠️ **Ce fichier était resté figé au 16 août 2026** (tout le contenu ci-dessous à
> partir de « Fusion Guide-Linux-Commandes.md » date de cette période ou d'avant) alors
> que `JOURNAL.md`/`STACK.md` ont continué d'être tenus à jour — exactement le type
> d'écart documenté dans `JOURNAL.md` (entrée 2026-09-05 : « Handoff en retard »). Le
> suivi actif de session vit en pratique dans `~/riemann_handoff/Handoff.md` (local,
> hors dépôt) — section « REPRISE ICI » — c'est lui qui contient le détail à jour.
> Resynchronisé ce jour à titre de pointeur court.
>
> Mis à jour : **12 décembre 2026** — voir « REPRENDRE ICI — résumé au 12/12/2026 (soir) » puis celui du 12/12 (matin) puis « REPRENDRE ICI — résumé au 08/12/2026 (après-midi) » puis « REPRENDRE ICI — résumé au 08/12/2026 » (site et wiki) puis « REPRENDRE ICI — résumé au 07/12/2026 » (TELANDROID) puis « REPRENDRE ICI — résumé au 06/12/2026 (nuit) » (TELANDROID) puis « REPRENDRE ICI — résumé au 06/12/2026 » (sauvegarde chiffrée, jeu 6) puis « REPRENDRE ICI — résumé au 01/12/2026 » puis « REPRENDRE ICI — résumé au 28/11/2026 (soir) » puis celui du 28/11 (TELANDROID) ci-dessous ;
> l'état du 21/11 est archivé juste après ;
> l'état du 15/11 est archivé juste après ;
> l'état du 14/11 puis celui du 11/11 sont archivés juste après ;
> l'état du 05/11 est archivé juste après ;
> les états du 03/11 (soir, après-midi, matin) sont archivés juste après ;
> l'état du 16/10 (nuit) est archivé juste après ;
> l'état du 15/10 (soir) est archivé juste après ;
> l'état du 10/10 est archivé juste après ;
> l'état du 06/10 (soir) est archivé juste après ;
> l'ancien état du 27/09 (chantier MCP OmniRoute clos, Vagues V1-V3 plan skills/MCP) est
> archivé en historique ci-dessous.
> État antérieur encore plus ancien
> (« 16 août 2026 (session courte, clôturée) ») — **Fusion dans
> `Guide-Linux-Commandes.md` des commandes de la session d'administration à distance
> du 15/08/2026** (`~/Téléchargements/Ajout-Guide-Linux-Commandes-20260815.md` :
> SSH+doas non-interactif, syspatch/pkg_add OpenBSD, apt PC2/PC3, vérification des
> users du cluster, désactivation auto-login, prompt ksh PS1, aide-mémoire vi, arrêt
> de process par tty, extinction/reboot OpenBSD, navigation consoles virtuelles).
> Contenu intégré **sans duplication** dans les sections existantes (§4 SSH — piège
> TTY doas/sudo ; §6 OpenBSD — Patches/Paquets enrichis + 4 nouvelles sous-sections
> prompt ksh/tty/extinction/consoles) et **3 nouvelles sections créées** (§23 apt
> PC2/PC3, §24 users cluster + auto-login, §25 vi) ; 3 lignes ajoutées au tableau
> « Leçons importantes apprises ». Diff vérifié avant commit (244 insertions, aucune
> suppression). En-tête/pied de page du guide resynchronisés (1316 lignes exactes).
> Commit `166b7ba` (wiki/master) poussé sur `origin/master`. Fichier temporaire
> supprimé après confirmation de la fusion.
>
> Session précédente (9 août 2026, clôturée) — **Harmonisation des
> fichiers dupliqués + enrichissement du site public (liens explicatifs), colonne
> Analyse passée à 100% PDF SANS AUCUNE EXCEPTION, tous les liens du tableau v1→v16
> vérifiés un par un, 2 erreurs factuelles corrigées (v8), ligne v6 manquante
> ajoutée — tableau désormais 15 lignes complètes.** Recensement complet des
> fichiers en plusieurs copies (wiki/`docs`/`.claude/skills`/`skills_export`/racine) :
> fusion de `Formules_zeta.md` (§31 v16 ajouté, manquant côté wiki), propagation des
> versions à jour partout, suppression de 3 fichiers orphelins (`JOURNAL.md` racine
> — contenu unique fusionné dans le wiki avant suppression —, `handoff/Handoff.md`
> hors-git, `docs/phase-c-illinois-SKILL.md` mal placé) **+ 2 doublons PDF orphelins
> trouvés a posteriori dans `docs/pdf/`** (octet pour octet identiques à des
> fichiers déjà corrects dans `pdf/optimisation/`, supprimés). **Règle permanente
> ajoutée** (ce fichier + `STACK.md`) : vérifier la synchro des copies avant de
> travailler dessus. **Site public enrichi** : colonne « Formule principale » du
> tableau v1→v16 rendue cliquable + nouvelle colonne « Analyse » (rapports
> `analyse_problemes_vN_vN+1`, **100% en PDF, 0 exception** — dernière, `v7→v8`,
> résorbée par génération du PDF depuis le wiki via `scripts/build_pdf_riemann_CM.
> sh`). **3 liens morts détectés et corrigés** (v2→v3, v3→v4 — pages wiki jamais
> créées ; colonne entière repassée en PDF sur décision hprzeta pour fiabilité).
> **2 erreurs factuelles trouvées et corrigées sur la ligne v8** (vérification
> demandée des colonnes Algorithme clé/Gain contre `STACK.md`/`Formules_zeta.md`) :
> « 64→80 bits » → **« 116→80 bits »** (confirmé par 2 sources), Gain « — » →
> **« ×1.06 vs v7 »** (documenté mais absent du site). **Ligne v6 manquante ajoutée**
> (vérification demandée des colonnes Temps/Ver. : v4 et v11 légitimement absents
> — v4 défaillant, v11 jamais implémenté [corrigé le 11/11/2026 : cache (fa,fb), voir `analyse_problemes_v10_v12` §2] — mais v6 était un jalon réel et validé,
> déjà référencé par la ligne v7 « ×4.2 vs v6 » sans exister lui-même) — le PDF
> `analyse_problemes_v6_v7.pdf` (pré-existant, c'est le fichier dont le doublon
> `docs/pdf/` avait été nettoyé plus tôt) sert enfin de lien Analyse. **Vérification
> exhaustive** : les 24 puis 26 liens du tableau testés individuellement — ancres
> wiki comparées aux `href="#..."` réels de GitHub, PDF vérifiés HTTP 200 + en-tête
> `%PDF` + taille en octets exacte ; Temps recoupé zéros/durée pour 14 lignes,
> concordant partout. **4 branches + wiki synchronisées et vérifiées en ligne (5
> cycles complets)**, toutes poussées sans conflit ; build GitHub Pages confirmé et
> site re-fetché en direct après chaque cycle. Commits clés : `d99d7a1`, `b336590`,
> `16b08d1`, `e981a60`, `e1ffb58`, `c1519f6`, `467508f`, `9a66372`, `17c54cf`,
> `56bd559` (`Riemann_Lab_C`) · `fb18bcc`, `e7985fb`, `6e61540`, `2457a32`, `f4ed0cd`,
> `e2859a1` (wiki). Aucune action bloquante en cours — chantier définitivement clos.

---

## 📍 REPRENDRE ICI — résumé au 12/12/2026 (soir) — dossiers renommés, tri des fichiers non suivis (comptages seulement)

- **Publié (troisième session) :** dossiers locaux renommés, un par projet claude.ai (`securite`, `skills`, `monito`, `reseau`, `clonage`, `debug`, `math` + `hr`, `backup` ; `rag` dans `vault`), chemins des ETAT à jour ; wiki `b1c4fc0`, code `Riemann_Lab_IA` jusqu'à `351237f`.
- **Fait (quatrième session) :** 450 fichiers non suivis sous `pdf/` classés ; fichiers sensibles ajoutés aux exclusions git locales ; 70 rapports contrôlés par le détecteur puis déplacés hors du dépôt, sans suppression (empreintes identiques). Non suivis : 450 → 357. Aucun commit de code.
- **Ouvert :** sort des 70 rapports déplacés et des 357 fichiers restants ; contrôle visuel des images non déclaré ; les points de l'entrée du matin restent ouverts.
- **Prochaine action :** rien d'engagé sans OK de hprzeta ; la liste à jour est dans le Handoff local.

## 📍 REPRENDRE ICI — résumé au 12/12/2026 — contrôles, durées v14/v15 « hors rescan », formules du plancher, PDF d'analyse

- **Publié :** wiki `278f921` (v15 précisée « hors rescan », formules du plancher et de `plan_v6_riemann` recalculées, Handoff) ; code `Riemann_Lab_IA` `c6e49ea` (3 PDF d'analyse régénérés : v10→v12, v1→v16, v13→v15). Rendu en ligne du Plancher § 2 vérifié.
- **Constaté (journaux du 04/07) :** v14 = 9,42 min avec rescan (7,7 min hors rescan) ; v15 = 5,39 min avec rescan (4,4 min hors rescan). L'Objectif 2 (T=100k < 5 min) n'est donc atteint **que hors rescan**. Formules du plancher : ≈ 73 s (et non 530 s) et ≈ 147 min (et non 8,8 min) ; la mesure v12 reste 9,2 min.
- **Consigné après coup (08/12 après-midi) :** « hors rescan » v14 publié (wiki `29d7489`, site `b5fead4`) ; `zeta-scan-tel` accepte `N`, `CaptureLotN`, `ScreenLotN` (`bce68c4`) ; `CaptureLot3` copié (143 fichiers, sha256 conformes) ; récapitulatif PDF du site `9193650`.
- **Ouvert :** le 8,50 min de v13 n'a pas de journal local à T=100k (rescan inclus ou non : non vérifié) ; § 4 du Plancher à relire (dépend de la formule corrigée) ; `scripts/build_pdf_riemann.sh` à corriger (lecteur `gfm` : tableaux coupés ; formules écrites à la syntaxe GitHub (dollar entouré d'accents graves) : échec de compilation) ; tri thématique des 143 fichiers de `CaptureLot3` (sur accord) ; points R encore ouverts ; rapports du jour à déposer dans SITE ZETA.
- **Prochaine action :** rien d'engagé sans OK de hprzeta ; la liste à jour est dans le Handoff local.

## 📍 REPRENDRE ICI — résumé au 08/12/2026 (après-midi) — durée v12 recalée, points clos et ouverts

- **Publié :** durée du run v12 à T=100 000 = 9,2 min (250 zéros/s, ×2,58 contre v10), wiki `1e315d6`, site `62992c3` sur les 4 branches ; libellé du lien Hejhal & Odlyzko corrigé.
- **Clos :** fiches TELANDROID relues et boîte à idées déposée dans les projets claude.ai ; D32 (renommage), D33 (§ 8), D34 (modèle v3.3) confirmées et deux PDF d'Odlyzko ouverts (déclaré par hprzeta) ; mention « hors rescan » pour v14 publiée (wiki `29d7489`, site `b5fead4`, vérifiée en ligne).
- **Ouvert :** formules du plancher (`Plancher-Hardware-Architecture` § 2, `plan_v6_riemann`) ; PDF publiés à régénérer ; rapport complet de la session à déposer dans TOOLS ZETA ; points R encore ouverts (skills, TELANDROID).

## 📍 REPRENDRE ICI — résumé au 08/12/2026 — site et wiki corrigés et contrôlés

- **Publié :** code `Riemann_Lab_IA` `86002f1` (reporté sur les 3 autres branches) ; wiki jusqu'à `d21159a`, puis cette mise à jour.
- **Fait :** formules du wiki, nombres de zéros, animations sur mobile, compteurs de lignes, liste des skills ; seuils de contexte sans commit ni push automatique (détail : `JOURNAL.md` du 08/12).
- **Ouvert :** durée du run v12 à trancher ; 2 PDF externes à vérifier ; points TELANDROID et skills en attente de hprzeta.
- **Prochaine action :** rien d'engagé ; la liste à jour est dans le Handoff local.

---

## 📍 REPRENDRE ICI — résumé au 07/12/2026 — TELANDROID : tri de deux lots, rangement, copie par numéro de lot (comptages seulement)

- 163 fichiers triés puis 9 d'un nouveau lot ; boîte à idées à 85 idées ; lots triés rangés à part (rien supprimé).
- La copie depuis le téléphone prend désormais les numéros de lots (`zeta-scan-tel N`), avec simulation puis confirmation.
- Un skill candidat proposé (réponses plus courtes), à examiner ; rien créé.
- Code publié : `c131a6f`, `6597f9f` (`Riemann_Lab_IA`).
- Suite : dépôts manuels dans claude.ai, relecture de quelques fiches avant tout dépôt complet.

## 📍 REPRENDRE ICI — résumé au 06/12/2026 (nuit) — TELANDROID : vérification en lecture seule, deux lots copiés, garde de doublons exercée (comptages seulement)

**Détail** : `JOURNAL.md` (entrée 2026-12-06 « TELANDROID »). *Résumé sans nom de fichier, sans adresse, sans chemin de média.*

- **Fait** : vérification en lecture seule (aucun état plus récent que le 28/11 ; aucune valeur secrète dans les 6 fiches signalées) ; deux nouveaux lots copiés depuis le téléphone (lecture seule, jamais de suppression) : **163 fichiers copiés, 0 échec**, tailles et empreintes identiques à 163 sur 163 ; **3 contenus déjà connus** ont été détectés et non recopiés ; l'écart de 2 fichiers d'un lot ancien est identifié et traité (choix de hprzeta : lignes marquées « supprimées en local »).
- **Chiffres** : registre de 2 299 lignes (2 274 présents, 21 supprimés en local, 3 doublons de contenu), toutes en fins de ligne CRLF ; lots locaux : 956, 1 043, 112, 33 et 130 fichiers ; boîte à idées inchangée (82 idées, 460 médias).
- **Établi / non établi** : établi (mesuré) : la garde contre la recopie d'un contenu déjà connu fonctionne sur de vrais fichiers ; le script de synchronisation **trie le registre à chaque écriture** : 1 162 des 2 132 anciennes lignes ont changé de numéro (contenu inchangé), les numéros de ligne cités avant le 06/12 sont donc périmés. Non établi : la cause du retrait des 2 fichiers (hypothèse non prouvée) ; la transmission de l'audit des skills du 28/11 au projet concerné (aucune trace).
- **Poussé** : dépôt de code, branche `Riemann_Lab_IA`, `e4d213c..019ad28` (rapports de la session, sans média ni secret). **Local, non commité** : médias, registre, ETAT, scripts, copies de dépôt. **Wiki** : ce Handoff, `JOURNAL.md` et `STACK.md` commités puis poussés à la clôture (`master`, sans `--force`).
- **Prochaines étapes** : (1) tri thématique des deux nouveaux lots et rattachement à la boîte à idées ; (2) transmission des documents de skills au projet concerné (à confirmer) ; (3) commit éventuel des rapports TELANDROID plus anciens, après audit ; (4) point sensible n° 9 de la sauvegarde (déjà noté ci-dessus) ; (5) **O12** : suivi dans `pdf/secur/ETAT_SECURITE_ZETA.md`.

---

## 📍 REPRENDRE ICI — résumé au 06/12/2026 — sauvegarde chiffrée hors-Git (jeu 6) : réparée, envoyée, restauration prouvée (comptages seulement)

**Détail** : `JOURNAL.md` (entrée 2026-12-06) et `STACK.md` (pipeline de sauvegarde). *Résumé sans adresse, sans phrase et sans chemin personnel ; le calcul des zéros n'a pas été touché.*

- **Cause trouvée** : la liste des fichiers ignorés par git était lue sans `-z` ; un seul nom accentué (sur 37 chemins) était écrit en octal et faisait échouer `tar`. Le script affichait pourtant « Termine ». **Aucune copie hors site des secrets n'existait** avant ce soir.
- **Corrigé (3 correctifs, un à la fois, avec copie `.bak` et `diff`)** : `-z` ; pré-contrôle de tous les chemins avant la phrase de passe ; message final fidèle au résultat (code 1 si un jeu échoue). Code `13a352a`, **poussé sur `Riemann_Lab_IA` sans `--force`**.
- **Mesuré** : archive chiffrée de 193 385 151 octets sur Proton ; **restauration testée** : 63 fichiers, 63 identiques (`sha256`), 0 différent ; dossier de test supprimé après accord.
- **Établi / non établi** : la rotation des anciennes archives n'a pas été exercée (une seule archive) ; le cron de 02h30 n'inclut pas le jeu 6 (phrase manuelle, par conception).
- **▶ À FAIRE** : (1) corriger le point sensible n°9 du document privé du cluster (PDF et animation), qui dit encore « non sauvegardé » ; (2) garder la phrase de passe hors de PC1 ; (3) refaire le jeu 6 après tout changement important de `secrets_local` ou du dossier d'inventaire privé.

---

## 📍 REPRENDRE ICI — résumé au 01/12/2026 — guides de scripts remis à jour (comptages seulement)

**Détail** : `JOURNAL.md` (entrée 2026-12-01 « Guides de scripts »). *Résumé sans adresse ni chemin personnel ; le calcul des zéros n'a pas été touché.*

- **Fait** : le guide privé des scripts passe de 1 476 à **1 677 lignes** (37 pages en PDF). Nouvelle section **8f** : 12 scripts jusque-là absents du guide (tableau de diagnostic, hook de dépôt SITE ZETA, contrôle des skills, suivi des runs dans git, log lisible, chaîne d'observation d'un run, deux générateurs de PDF) et les outils `tools/` (clé API, alias, renvoi au README du traducteur). Deux descriptions périmées corrigées : `wg_auto.sh` (v3, anti-boucle du 29/11) et `zeta_backup_horsgit.sh` (le jeu 6 inclut le document secret du cluster). Le menu `zeta-script` est aussi remis à jour (`zeta_script.py`) : 8 alias sans libellé corrigés, 67 entrées, numérotation du guide (§10b) recalée. Deux nouveaux PDF datés du 01/12 : privé et **publiable** (contrôle résiduel : 0 IP, 0 MAC, 0 DDNS).
- **Établi / non établi** : syntaxe vérifiée (`bash -n` / analyse Python) pour les 16 scripts ajoutés ou modifiés ; seuls `skills_manifest_check.sh` et la simulation de `zeta_runs_suivre.sh` ont été exécutés (lecture seule). L'anti-boucle de `wg_auto.sh` n'a pas été rejoué ; `check_proton.sh` et `fix_proton.sh` (sur PC3) n'ont pas été revérifiés. Les scripts modifiés entre le 01 et le 11/11 (distribution, progression, sync PC2) n'ont pas été relus ligne à ligne face au guide.
- **Seconde passe du 01/12 (relecture du code des scripts modifiés du 01 au 11/11)** : 8 écarts corrigés dans le guide (v17 au lieu de v15/v16, vitesses par défaut, turbo de session conservé, touche r, sync PC2 V17, e-mails masqués…). **Règle de nommage : tout alias de script commence par `zeta-`** : `wg-auto`, `vpn-on`, `vpn-off` renommés `zeta-wg-auto`, `zeta-vpn-on`, `zeta-vpn-off` ; le menu `zeta-script` compte 70 entrées. Nouveaux PDF `…_20261201b` (privé et public).
- **Correction du soir (01/12)** : les débits par défaut de `zeta_distribute.py` ne sont PAS 1121 / 472 z/s mais interpolés selon T (voir JOURNAL du 01/12, 20h) ; guide des scripts et Guide Run (v0.20) corrigés, PDF `…_20261201c`.
- **Fonctions de couleurs (01/12, soir)** : `zeta_set_bg` et `zeta_reset_bg` renommées `zeta-set-bg` et `zeta-reset-bg` (dans `~/zeta_colors.sh`, hors dépôt) ; `zeta_script.py` et le guide à jour ; PDF `…_20261201d`. Plus aucun alias ni aucune fonction de script sans préfixe `zeta-`.
- **Skills** : les 2 dérives signalées par `skills_manifest_check.sh` (`riemann-site-check`, `skill-install-audit`) sont **résolues le 01/12** (manifeste remis à jour, contrôle : 0 dérive) ; colonne « compte » du manifeste remplie le 01/12 d'après la copie synchronisée du compte : 13 identiques, 6 absents du compte, et **1 dérive restante, `riemann-site-check`** (le compte porte l'ancienne version) : `skills_manifest_check.sh` renvoie donc le code 1 jusqu'à ce que hprzeta repasse ce skill dans claude.ai.
- **À traiter** : **O12** : résolu le 29/11 (voir `STACK.md`) ; la mention « accès distant en panne » des résumés du 21/11 et du 28/11 est périmée.
- **Poussé (jamais `--force`)** : dépôt principal (`Riemann_Lab_IA`) : `1b63978`, `ba3c4b7`, `49ac36a`, `96fcfb0`, `ceedfdc`, `662201b`, `b6d2993` ; wiki (`master`) : `c17cd7f`, `2e50c4f`, `53e2a39`, `e6cf96c`, `3183e46`, `17c32cd`. **Non commité** : cette mise à jour du Handoff. **Hors dépôt** : PDF privé `…_20261201d` (exclu de git, contient des IP), `~/.bashrc` et `~/zeta_colors.sh` (copies `.bak-20261201`) ; les nouveaux noms d'alias ne sont actifs que dans un nouveau terminal (`source ~/.bashrc`).
- **Bye bye du 01/12** : turbo Zêta : **non actif** pendant la session (`TURBO_STATUS=INACTIF` avant et après, aucun état sauvegardé : rien à restaurer, mesuré) ; capture du terminal : **absente** (lancer `scripts/capture.sh` avant `claude` la prochaine fois).
- **▶ À FAIRE (noté par hprzeta le 01/12/2026)** : (1) **importer 7 archives dans claude.ai, Personnaliser puis Skills (PAS dans un projet)** : `grill-me`, `riemann-explicit-formula`, `riemann-viz`, `zeta-token-hygiene`, `zeta-video-digest`, `skill-install-audit` (ajouts) et `riemann-site-check` (remplace l'ancienne version du compte) ; les `.zip` sont dans le dossier temporaire de la session (à régénérer au besoin depuis `.claude/skills/<nom>/`, un `SKILL.md` par dossier) ; Claude in Chrome ne peut pas ouvrir les pages Paramètres/Personnaliser : import à la main. (2) **retirer des projets claude.ai** les 5 fichiers déposés par erreur dans un projet (règle du manifeste : aucune copie dans les projets). (3) **Relancer une session et dire « vérifie les skills »** : comparer les hashs de la copie synchronisée du compte au dépôt, puis mettre à jour la colonne « compte » du manifeste ; `skills_manifest_check.sh` repassera à 0 dérive quand `riemann-site-check` sera à jour dans le compte. *Observation de fin de session* : la liste des skills de la session montrait déjà 5 des 6 nouveaux (`riemann-explicit-formula`, `riemann-viz`, `skill-install-audit`, `zeta-token-hygiene`, `zeta-video-digest`), pas `grill-me` : présence constatée, identité des contenus non vérifiée.
- **Reste ouvert, sans urgence** : le guide des scripts et ses PDF du 01/12 disent que le contrôle des skills renvoie ensuite « le code 0 » ; depuis le remplissage de la colonne « compte », il renvoie **1** (1 dérive « COMPTE ≠ » : `riemann-site-check`) jusqu'à l'import dans le compte ; `md/cpmd/Guide_Scripts_Cluster_Zeta.md` est une copie de l'ancien guide du 17/10 (anciens noms d'alias).

---

## 📍 REPRENDRE ICI — résumé au 28/11/2026 (soir) — outil annexe : traducteur de vidéo EN→FR (hors dépôt)

**Détail** : `JOURNAL.md` (entrée 2026-11-28 « Traducteur de vidéo »). *Résumé sans adresse ni chemin personnel ; le calcul des zéros n'a pas été touché.*

- **Fait** : une petite application web locale, hors du dépôt, traduit les sous-titres anglais d'une vidéo YouTube en français avec le modèle Fable 5, lit le texte à voix haute (voix du navigateur) et fabrique un fichier MP3 avec une voix locale (Piper) ; testée de bout en bout dans Chrome sur une vidéo de 1 107 segments.
- **Chiffres mesurés** : traduction ≈ 8 à 10 min ; MP3 de 450 phrases en ≈ 4 min 30, fichier de 19 363 840 octets ; la voix, la pause et le MP3 ont été écoutés et validés par hprzeta.
- **Établi / non établi** : la pause n'est pas confirmée par le navigateur (validée seulement à l'oreille) ; le coût en crédits du test n'est pas mesuré ; les noms propres des sous-titres automatiques restent déformés (non corrigés).
- **Statut mathématique** : la vidéo test annonce une preuve de l'hypothèse de Riemann ; cette annonce n'a pas été évaluée (à passer par le registre de statut avant toute consignation).
- **Local, non commité** : tout (aucun commit ni push).
- **Prochaines étapes** : rien d'obligatoire ; pistes : correction des noms propres, voix calée sur les horodatages. Les étapes TELANDROID du résumé suivant et le point **O12** restent valables.

---

## 📍 REPRENDRE ICI — résumé au 28/11/2026 — TELANDROID : lots renommés, nouveau lot trié, boîte à idées à 82 idées (comptages seulement)

**Détail** : `JOURNAL.md` (entrée 2026-11-28 « TELANDROID »). *Résumé sans nom de fichier, sans adresse, sans chemin de média.*

- **Fait** : les deux lots anciens de la copie locale sont renommés (956 et 1 043 fichiers) et un nouveau lot de 114 médias est copié depuis le téléphone (lecture seule, empreintes identiques), puis classé par liens physiques ; le registre compte 2 133 lignes (2 113 présents, 19 supprimés en local) ; la boîte à idées passe de 74 à **82 idées** et 460 médias ; les scripts de synchronisation et de tri sont adaptés aux nouveaux noms de lots, avec un refus des lots anciens et une garde contre la recopie d'un contenu déjà connu ; 5 médias à thème divergent examinés, un seul reclassé.
- **Chiffres** : thèmes du nouveau lot : IA 65, ζ 20, maths 17, informatique 5, autre 6, à trier 1 ; 48 des 114 médias étaient des doublons de contenu déjà classés ; 83 fiches (une par idée, plus l'index) copiées pour un autre projet, 0 écart d'empreinte.
- **Établi / non établi** : la source des 2 vidéos non classées est une plateforme de vidéos courtes (prouvé), le sujet est probable ; la garde contre la recopie n'a pas été exercée sur un vrai fichier nouveau.
- **Local, non commité** : médias, registre, ETAT, rapports, scripts et dossier copié (hors dépôt ou non suivis par git).
- **Prochaines étapes** : (1) relecture des idées 75 à 82 ; (2) thème de la dernière vidéo non classée ; (3) test de la garde sur un vrai fichier nouveau ; (4) secrets visibles des anciens lots (risque accepté, à revoir) ; (5) **O12** : accès distant en panne, suivi dans `pdf/secur/ETAT_SECURITE_ZETA.md`.

---

## 📍 REPRENDRE ICI — résumé au 21/11/2026 — tri TELANDROID terminé (comptages seulement)

**Détail** : `JOURNAL.md` (entrée 2026-11-21 « TELANDROID »). *Résumé sans nom de fichier, sans adresse, sans chemin de média.*

- **Fait** : tri TELANDROID terminé : 2 018 fichiers copiés depuis le téléphone (1 048 captures, 970 de l'appareil photo), classés par liens physiques (0 octet en double) ; 19 fichiers « a_trier » supprimés de la copie locale seulement (statut `supprime_local` au registre, téléphone intact) : **1 999 fichiers dans `brut/`**. **23 rapports de comptage poussés** (`80d5a4a`, `Riemann_Lab_IA`, sans `--force`). **74 idées** réparties par projet claude.ai (fichiers `IDEES_POUR_<PROJET>.md`, local, dépôt à la main). ETAT TELANDROID mis à jour (local).
- **Chiffres** : 152 fichiers marqués sensibles au registre ; 1 988 classés, 30 exclus (messagerie et VPN) ; 125 fichiers classés « zeta » (ζ et hypothèse de Riemann) ; les « preuves de HR par IA » vues dans les vidéos sont une **affirmation non vérifiée**.
- **Local, non commité** : médias, registre, ETAT, `A_DEPOSER/`, deux outils de tri et un script de synchronisation adapté (hors dépôt).
- **Prochaines étapes** : (1) **O13 secrets** : risque accepté, à revoir ; (2) fiches de cours depuis les dossiers `zeta/` et `math/` ; (3) nettoyage des planches et images de vidéos (113 Mo, régénérables) ; (4) `docs/archive` option B ; (5) audit des 52 archives publiques ; (6) déposer les `IDEES_POUR_*.md` dans les projets claude.ai.
- **O12** : accès distant en panne, suivi dans `pdf/secur/ETAT_SECURITE_ZETA.md`

---

## 📍 REPRENDRE ICI — résumé au 15/11/2026 — sécurité du bastion : clé WireGuard de PC4 changée, panne du téléphone corrigée, wiki à jour

**Détail complet** : `JOURNAL.md` (entrée 2026-11-15). *Résumé volontairement sans détail d'infrastructure.*

- **Fait (commité et poussé, sans `--force`), wiki** : `6b317e2` (4 pages : `Guide-Linux-Commandes` §5, §6, §8 et leçons ; `Diagnostic-WireGuard-Hotspot` §10 mode n°6 et §5.5 corrigé ; `Guide-WireGuard-Acces-Distant` §4 ; `Migration-PC4-Compaq-CQ58-20260816` note du §7). Contrôle en ligne avec Claude in Chrome : 4 pages à 200, `.katex-error` 0, console sans erreur, tableaux intacts.
- **Fait sur le bastion (rapporté par hprzeta, non revérifié par Claude Code)** : clé WireGuard de PC4 régénérée sans affichage, ancienne clé et sauvegardes effacées, un pair inutilisé retiré, PC1 et téléphone remis à jour ; suivi du cron DDNS : 0 échec relevé à 18h45.
- **Cause trouvée** : le tunnel du téléphone échouait à cause d'un enregistrement `A` périmé du nom DDNS (préféré par l'appli Android) ; effacé, tunnel rétabli avec le nom. **Non élucidé** : pourquoi ce `A` existait encore après sa suppression du 22/08.
- **Établi** : le disque de PC4 est un disque dur mécanique (inventaire matériel du 11/11) : `rm -P` y est fiable ; `/`, `/home`, `/tmp`, `/usr`, `/var` sont des partitions séparées. PC1 coupe volontairement son tunnel sur le Wi-Fi de la box (hook réseau) : « No such device » à la maison n'est pas une panne.
- **Local, non commité** : rapports O10 et O8b, Handoff sécurité, diagnostic privé, dossier `pdf/site/maj_site_20261115/` (diffs, captures `_apres`).
- **Leçons** : voir « Leçons importantes » de `Guide-Linux-Commandes` (joker `*.conf` dans un dossier root, `diff` qui afficherait une PSK, `code=$?`, `tcpdump -tttt`, `find -xdev`).
- **Prochaine action (décision de hprzeta)** : les points sécurité restants vivent dans le suivi privé ; le reste de la mise à jour du site est confié à claude.ai ; commit du dossier `pdf/site/maj_site_20261115/` après audit (aucun `git add` sans validation).

---

## 📍 REPRENDRE ICI — résumé au 14/11/2026 — formules du wiki corrigées, SSH de PC2 et PC4 mesuré, test automatique V2

**Détail complet** : `JOURNAL.md` (entrée 2026-11-14). *Résumé volontairement sans détail d'infrastructure.*

- **Fait (commité et poussé, sans `--force`), wiki** : `382c030` et `c81894c` (nuit du 13/11 : 9 pages et l'index) ; `81b0311`, `1b608b2`, `85daa59`, `5da032d` (journée du 14/11 : 6 pages de formules, note de gabarit retirée d'Optimisation, ligne 3199 de JOURNAL, règle KaTeX n°5 dans `STACK.md`, note « Provisoire » sur `PasswordAuthentication` dans `Architecture-Cluster-Zeta.md`). Contrôle en ligne avec Claude in Chrome : pages corrigées à 0 zone rouge, `.katex-error` 0, console sans erreur.
- **Clos par décision (laissés tels quels)** : `JOURNAL` 2776 et 4090-4091 (textes bruts), `knowledge_base_obj2`, `analyse_problemes_v8_v9`, `Katex-cheatsheet`. **Y1 à Y3** (`Methode`, `niveau-0-prerequis`, `animation_prec_mpfr.html`) : aucun défaut mesuré. **`Formules_zeta` lignes 707, 748, 1591** : rendues correctement (630 formules, 0 erreur), aucun commit nécessaire.
- **Mesuré en lecture seule** : PC2 et PC4 n'acceptent que la clé publique (authentification « none » : `publickey` seul) ; `sshd -T` non lu (droits root).
- **Local, non commité** : test automatique V2 du site (contrôles de liens, de lignes, de secrets et de formules faits par un script avant l'appel à Claude, sans Bash pour Claude ; essai forcé validé) ; dossier de livrables `pdf/site/maj_site_20261114/` (rapports, captures, `A_DEPOSER/`).
- **Leçons** : un bloc `` `$$` `` doit être précédé d'une ligne vide (règle n°5 de `STACK.md`) ; écrire les `.md` avec l'outil Write ou un heredoc protégé `<<'EOF'` (un heredoc non protégé développe `$$` en PID).
- **Prochaine action (décision de hprzeta)** : PC2 — `PermitRootLogin` non défini = `prohibit-password` (root par clé possible), aligner sur PC4 (`no`) avec le skill `riemann-bastion-hardening` ; commit du dossier `pdf/site/maj_site_20261114/` sur `Riemann_Lab_IA` ; nouvel essai forcé du test automatique pour éprouver la règle 10 ; restes du 12/11 (liens du README, V17 sur PC1 seul avec turbo).

---

## 📍 REPRENDRE ICI — résumé au 11/11/2026 — site et wiki remis à l'état réel (V17), matériel du cluster mesuré

**Détail complet** : `JOURNAL.md` (entrée 2026-11-11). *Résumé volontairement sans détail d'infrastructure.*

- **📌 À FAIRE (noté le 11/11/2026, demande de hprzeta) — mesurer la V17 sur PC1 SEUL AVEC TURBO.** But initial de la V17 : voir si le partage PC1+PC2 fait gagner du temps. Constat de hprzeta (à vérifier, non mesuré ici) : il semble que tout ait tourné sur PC1 et sans turbo ; le site dit déjà qu'à T=100 000 PC2 est sous-utilisé. Comparer à la v16 (1,6 min, PC1, turbo, 08/08/2026) : le chiffre V17 « 2 min 40 s PC1 seul » n'est pas comparable tant que les conditions (turbo, charge PC2) ne sont pas vérifiées (`scripts/zeta_turbo_status.sh` avant/pendant le run). Lancer via `zeta-run` / `zeta_run.sh` (jamais `compute_zeros_*.py` direct), T=100 000, après OK de hprzeta.
- **Fait (commité et poussé)** : wiki `d0edac9` (Lot 1) et `c0cb21a` (Lot 2) ; site `4400a80`, `5b18d3c` sur les 4 branches du dépôt (`Riemann_Lab_C` `8bf38d6`, `main` `74069f5`, `Riemann_Lab_Test` `c78e97d`). Site : V17 en production, 12 animations, RAG (1258 passages), run 5·10⁶ complété (10 016 474 zéros, 97 retrouvés), issues réelles. PDF `analyse_problemes_v16_v17` régénéré. Poussés ensuite le 11/11 : wiki `daedaa7` (clôture), code `96cccc2` (ancre) et `fcf4921` (README), sur les 4 branches.
- **Mesuré (11/11)** : RAM / OS des 5 machines (PC1 16 Go Ubuntu 24.04.5 ; PC2 8 Go Debian 12 ; PC3 6 Go Linux Lite 3.8 ; PC4 4 Go OpenBSD 7.9 ; PC5 2 Go Debian 12) ; `STACK.md`, page Configuration et carte PC1 du site corrigés ; listes matériel privées dans `~/zeta_inventaire/MATERIEL/`. Liens du site : 61 externes en HTTP 200, PDF valides ; rendu des pages vérifié (Playwright).
- **Commité ET poussé (suite du 11/11)** : wiki (commit « gains cumulés à T égal, v11, PC3 ») ; code `38fea36` (stats et gain à T égal du site) et `9c1c7bc` (guide RAG MD + PDF) sur `Riemann_Lab_IA`, portés par `cherry-pick -x` sur `Riemann_Lab_C` (`fd23ffa`, `2861da4`), `main` (`7085472`, `89af609`) et `Riemann_Lab_Test` (`59657da`, `5db94e9`).
- **Décisions de hprzeta appliquées le 11/11** : README ; statistiques du site (10 016 474 zéros, t max 5 000 000) ; gains cumulés à T égal (v2 → v16 ≈ ×7 490 à T=10 000, section dans `Etape-1-…`, notes sur 6 analyses datées) ; v11 = cache (fa,fb) ; matériel de PC3 = Acer Aspire M3203 ; commentaires d'état sur les issues #2 à #5 ; copie `pdf/vault/Guide-RAG` mise à niveau ; jeu de référence 5·10⁶ **reste interne** ; `build_pdf_riemann_CM.sh` corrigé. **Rien d'autre en attente** (optionnel : PDF des analyses annotées, contrôle Chrome JavaScript, run V17 complet).
- **Règle posée (11/11)** : chaque mise à jour du site range son dossier de livrables dans `pdf/site/maj_site_AAAAMMJJ/` (`CLAUDE.md` § « Mises à jour du site », `STACK.md`) ; `maj_site_20260912/` et `maj_site_20261111/` y ont été déplacés (commité, non poussé : `54204b1`, `d764bfc`).
- **Prochaine action (OK de hprzeta requis)** : pousser le rangement de `pdf/site/` et la règle (`Riemann_Lab_IA` ; `CLAUDE.md` sur `Riemann_Lab_C`, `main`, `Riemann_Lab_Test` ; wiki `master`), sans `--force` ; rien d'autre n'est en attente (optionnel : PDF des analyses annotées, contrôle Chrome JavaScript, run V17 complet).

---

## 📍 REPRENDRE ICI — résumé au 05/11/2026 — jeu 5·10⁶ complété (référence), rescan décalé en phase

**Détail complet** : `JOURNAL.md` (entrée 2026-11-05). *Résumé volontairement sans détail d'infrastructure.*

- **Fait (commité et poussé, 4 branches à niveau)** : 97 zéros manquants du jeu V13 à 5·10⁶ retrouvés (`localiser_manques.py`) et fusionnés (10 016 474 zéros, Turing complet) ; le jeu fusionné est la **référence 5·10⁶** (hors dépôt, publication non décidée). Rescan décalé en phase dans la V17 (`RESCAN_PHASE = 1/3`, commit `7e583d4`).
- **Mesuré** : 84 paires + 13 isolés ; les 13 isolés sont collés à la grille d'un worker V13 (≤ 6·10⁻⁷ d'un point). Rejeu V17 sur ces 13 : le scan principal les retrouve déjà → **aucun gain mesurable du décalage de phase** (cause plausible, non testée : correctifs V17 absents de la V13).
- **Documentation faite (poussée)** : `analyse_problemes_v16_v17.md` §6 (`989fd38`), `STACK.md` (`a725226`), en plus de `JOURNAL.md` et de ce fichier (`c388cd7`). Non fait : documentation dans le dépôt de code ; comparaison V13 vs V17 (cause plausible des 13 isolés, non testée).
- **Reste** : run V17 complet sur [14 ; 1,77·10⁶] seulement si on veut une validation de bout en bout (non jugé nécessaire) ; publication éventuelle du jeu de référence = décision à part.

---

## 📍 REPRENDRE ICI — résumé au 03/11/2026 (soir) — `STEP` à la consolidation, distribution V17, tolérance k = 2 (NON commité)

**Détail complet** : `JOURNAL.md` (entrée 2026-11-03 — soir). *Résumé volontairement sans détail d'infrastructure.*

- **Fait (mesuré, non commité)** : `consolider()` reçoit `step=STEP` (les 3 paires de `worker_005` du run T = 400 000 sortent de la quarantaine ; rejeu T1b : AMBIGUOUS 4→0) ; `zeta_distribute.py` passé de la V15 à la V17 ; `_marge_bracket = max(1e-10, 2·ulp(t))` aux deux tests « zéro dans son bracket » (`compute_zeros_v17.py`). 28 tests OK.
- **Décidé** : k = 2. Le patch C `illinois_arb.c` est sans effet mesurable (0 ulp d'écart sur 900 zéros) et n'est **pas** appliqué.
- **Reste** : audit des lignes ajoutées puis commit + `cherry-pick -x` sur les 3 autres branches (sur « go ») ; tester `zeta_distribute` V17 (synchroniser `scripts_v17/` sur PC2 avant) ; complément du jeu 5·10⁶ (script de dichotomie à écrire d'abord) ; gain de `STEP` à T ≥ 10⁵ non mesuré par un run complet.

---

## 📍 REPRENDRE ICI — résumé au 03/11/2026 (après-midi) — run V17 T = 400 000, élargissement du bracket validé

**Détail complet** : suivi privé du projet (hors dépôt) · `JOURNAL.md`. *Résumé volontairement sans détail d'infrastructure.*

- **Fait (mesuré)** : run V17 à T = 400 000 (10 h 24) → 640 523 zéros, Turing-Backlund INCOMPLET (3 manquants) ; les 3 zéros étaient hors de leur bracket de ≈ 2,5·10⁻⁷ (Z sans changement de signe aux bornes, l'affinage échouait) ; ajoutés au CSV → **640 526 zéros, Turing COMPLET**.
- **Correctif** : `_elargir_bracket` dans `compute_zeros_v17.py` (marges 0,25/0,5/1/2 × largeur, première avec vrai changement de signe) ; méthode `arb_C_elargi` tracée. Commit `d7fd9ac` (+3 tests, 28 OK).
- **Validation en conditions réelles (4 échecs sur 4)** : rejeu des workers 5 et 7 avec leur grille d'origine (même `t_start`, même `STEP`) → 0 échec, `arb_C_elargi` se déclenche et retrouve 286 692,102335 ; 306 086,798287 ; 381 076,737150 ; 385 415,724270, valeurs identiques à celles ajoutées à la main.
- **Piège** : rejouer par `--t-min/--t-max` ne teste PAS le correctif (le découpage décale la grille de scan et les zéros sortent par le chemin normal).
- **Vérifié** : 3 paires mises en quarantaine AMBIGUOUS par ce rejeu (écarts 0,006 à 0,010) sont de vrais zéros distincts (`mpmath.siegelz`, signes −/+/−, racines recalculées identiques) ; cause : la consolidation ne recevait pas `STEP`.
- **Non fait** : fournir `STEP` à la consolidation ; complément 5·10⁶ ; `zeta_distribute` appelle encore la V16.
- **Prochaine action (OK de hprzeta requis)** : décider pour `STEP` à la consolidation, puis les actions 3 à 6 du résumé du 01/11 ci-dessous.

---

## (matin) 📍 REPRENDRE ICI — résumé au 03/11/2026 — la production lance la V17

**Détail complet** : suivi privé du projet (hors dépôt) · `JOURNAL.md`. *Résumé volontairement sans détail d'infrastructure.*

- **Fait** : `scripts/zeta_run.sh` lance désormais `compute_zeros_v17.py` (consolidation `consolider()` à la place de `dedupliquer(0,01)`, journal JSONL des échecs d'affinage à la place de `except: pass`, checkpoints atomiques). Commit `43134dd` sur `Riemann_Lab_IA`, porté par `cherry-pick -x` sur `Riemann_Lab_C` (`7e45de5`), `main` (`eb960a4`) et `Riemann_Lab_Test` (`d9636dd`), le tout poussé. Retour arrière : copie locale `.bak-20261103` du script.
- **Validation (mesurée)** : run T = 20 000 → 22 491 zéros ; Turing-Backlund complet (0 manquant) ; LMFDB 20/20 (écart max 1,27·10⁻⁹) ; consolidation 22 497 → 22 491 (6 doublons aux pivots entre workers, 0 ambigu, 0 invalide) ; 0 échec journalisé.
- **Limite** : le gain de la V17 sur les paires serrées à grande hauteur (T ≥ 100 000) n'est **pas mesuré** (le run V17 à 5·10⁶ n'a jamais été lancé). Résultat observé sur un seul intervalle, pas une preuve de correction à toute hauteur.
- **Non fait** : la règle de voisin à 0,01 du rescan V17 (`compute_zeros_v17.py:1270`) est inchangée (elle ne retire que des zéros issus du rescan) ; `zeta_distribute` appelle encore la V16.
- **Prochaine action (OK de hprzeta requis)** : run V17 à T = 200 000 ou 400 000 pour comparer les manquants à la V16 (5 à T = 400 000), puis les actions 3 à 6 du résumé du 01/11 ci-dessous.

---

## 📍 Historique — résumé au 01/11/2026 (soir) — PC2/V16, distribution, précision, validation de Turing

**Détail complet** : suivi privé du projet (hors dépôt) · `JOURNAL.md` (entrée 2026-11-01). *Résumé volontairement sans détail d'infrastructure.*

- **Fait (code commité et poussé sur les 4 branches ; ce wiki aussi)** : V16 validée sur PC2 (mêmes zéros que PC1 à ≤ 1 pas de flottant ; rapport de débit PC1/PC2 ≈ 2,6 sur [14 ; 10⁵], 5,4-6,2 pour planifier un pivot) ; premier run distribué réel PC1+PC2 à T = 20 000 (22 491 zéros, Turing complet) ; second pas de Newton conditionnel (|Z′| < 3) dans `illinois_arb.c` ; scripts de distribution, d'enveloppe, de suivi et de turbo corrigés ; `turing_validation.N_exact` corrigé (formule fausse de −1 quand frac(θ/π) > 0,5) ; nouveau dossier de tests `tests_turing/`.
- **Constats** : la tolérance « 1e-12 » absolue est impossible en `float64` au-delà de t ≈ 16 384 (il faut une tolérance relative) ; `pandas.read_csv` sans `float_precision` altère 13 % des valeurs de 1 à 2 pas ; les « surplus » de Turing des journaux étaient des artefacts de `N_exact`.
- **Jeu V13 à 5·10⁶ : 97 zéros manquants expliqués** — ≈ 85 vraies paires de zéros distants de moins de 0,01 supprimées par `dedupliquer(tolerance=0.01)` (comme au test T1b du 15/10) et ≈ 12 zéros isolés perdus en silence quand l'affinage puis son repli `mpmath` échouent (`except Exception: pass`, mécanisme reproduit). **Nuance** la cause retenue le 06/09 (formule de Riemann-Siegel tronquée à bas $t$) : elle n'explique pas l'essentiel (≈ 85 sur 97) mais reste à tester pour les ≈ 12 manques isolés, concentrés à t < 8·10⁵ ; voir `STACK.md`.
- **À décider** : remplacer la déduplication à 0,01 par la consolidation V17 et journaliser les échecs d'affinage ; compléter ou non le jeu à 5·10⁶ (estimation : de 35 min à 30 h selon l'option) ; brancher la V16 dans la distribution et lancer un run distribué à T = 100 000 ; choix de la tolérance relative.
- **Commité et poussé** (4 commits sur `Riemann_Lab_IA` : `6263b1e`, `2f5b4be`, `180a63a`, `d750e3f`, puis portés par `cherry-pick -x` sur `Riemann_Lab_C`, `main` et `Riemann_Lab_Test` ; les PDF et scripts d'infra restent sur IA uniquement) : `scripts/zeta_distribute.py`, `scripts/zeta_distribute_run.sh`, `scripts/zeta_run_progress.py`, `scripts/zeta_turbo_on.sh`, `tests_turbo/test_zeta_turbo.py`, `src/calculs/optimisation/turing_validation.py`, `src/calculs/optimisation/c_modules/illinois_arb.c` et `.so`, nouveau `tests_turing/` (4 commits, voir ci-dessus). **Suite du 01/11 (nuit), poussée et portée sur `Riemann_Lab_C`, `main`, `Riemann_Lab_Test`** : `CLAUDE.md` corrigé (11 services arrêtés, non 12 ; `1d5b8f1` sur IA) ; **outils d'observation d'un run** (`a1708fc` : `zeta_mon_run.py` avec l'option `ZETA_MON_EXTRA=oui`, désactivée par défaut, et les scripts `zeta_proc_sample.py`, `zeta_plot_proc.py`, `zeta_log_live.py`, `zeta_log_graphes.py`) ; GitHub Pages vérifié : servi par `Riemann_Lab_IA`, dossier `/docs`, build « built » (`main` ne publie pas le site). **À décider** : sort de l'index `monitoring/Monitoring-Runs.md` (modifié, non commité) et des ≈ 30 Mo de dossiers de runs non suivis (committer avec l'index, restaurer, ou sortir l'index du suivi).

---

## 📍 Historique — résumé au 16/10/2026 (nuit) — Monitoring Zêta

**Détail complet** : suivi privé du projet (hors dépôt) · `JOURNAL.md` (entrée 2026-10-16 22h30). *Résumé volontairement sans détail d'infrastructure.*

- **Fait (commit `2de45af`, 4 branches à niveau)** : le dossier `monitoring/` enregistre 1 mesure/s (température, fréquence, charge, RAM) des 5 machines et génère à la fin de chaque run un rapport (3 graphiques, MD + PDF). Les 5 machines répondent ; le logger et le détecteur de runs sont actifs. `zeta-script` liste désormais les 10 commandes du monitoring ; `monitoring/README.md` décrit la procédure avant / pendant / après un run.
- **Non vérifié** : la détection et le rapport sur un **vrai** run (chaîne seulement validée à blanc). **Test prévu demain** sur un run court avant tout gros run.
- **À décider** : publication du reste de `monitoring/` (code + page wiki « Monitoring »), sort des anciens scripts en doublon dans `scripts/`.
- **Non commité** : plusieurs fichiers de `monitoring/`, `.gitignore`, archives de discussion, `resultats_v17/`.

---

## 📍 Historique — résumé au 15/10/2026 (soir) — V17 phase P0

**Détail complet** : suivi privé du projet (hors dépôt) · `JOURNAL.md` (entrée 2026-10-15 22h00). *Résumé volontairement sans détail d'infrastructure.*

- **Fait (commit `c46c12b`, 4 branches à niveau)** : `consolider()` non destructif (statuts `DUPLICATE_CONFIRMED` / `DISTINCT` / `AMBIGUOUS`, provenance et journal de décisions), tests D1-D13 + 2 compléments (**16/16 PASS**), rejeu T1b et Z-sign ciblé, dans `scripts_v17/` et `tests_v17/` (nouveaux fichiers ; V16 et données brutes intacts, SHA-256 vérifiés).
- **Résultat T1b** : 185 821 bruts → 185 810 (ancienne dédup) → **185 814 consolidés** (contrôle de cohérence, pas une preuve d'exhaustivité). 7 doublons de frontière confirmés individuellement ; **4 paires rapprochées laissées `AMBIGUOUS`** ; le Z-sign (mpmath dps 30 et 50, 2 changements de signe stables par paire) les **corrobore numériquement**, sans certification.
- **Corrigé en revue** : la règle de distinction par $\text{STEP}$ (R-DIST1) ignorait les rayons d'incertitude (défaut révélé par D5) ; une règle R-RAYON a été ajoutée. R-DIST1 **n'est pas validée** comme règle générale.
- **Constats** : $\text{STEP}$ dépend de $T_{max}$ seul (constant sur l'intervalle) ; le déficit de v13 est réparti en $t$ (pas concentré dans les segments 0-1) ; le dossier du run V16 à 5M est vide (valeurs rapportées non vérifiables).
- **À décider** : phase suivante (checkpoints périodiques, journal des exceptions, contrôles Turing/LMFDB sur sous-intervalle, conservation de bracket/résidu/rayon dans les CSV) ; certification FLINT à mesurer d'abord sur quelques zéros ; docs obsolètes à corriger après validation. Rien de lourd ne se lance sans accord.
- **Non commité** : `.gitignore`, archive `discusion_claude_2026-10-10.*`, `resultats_v17/` (sorties), plusieurs scripts non suivis.

---

## 📍 Historique — résumé au 15/10/2026 (après-midi)

**Détail complet** : suivi privé du projet (hors dépôt) · `JOURNAL.md` (entrée 2026-10-15 17h30). *Résumé volontairement sans détail d'infrastructure.*

- **Test T1b — déduplication de v16 (hypothèse §3.1 confirmée sur un intervalle)** : scan ciblé de [4 900 000 ; 4 986 000] (33 min) : 185 821 zéros bruts, 185 810 après déduplication. Sur les 11 supprimés, **7 sont des doublons artificiels** (même racine trouvée par deux segments voisins) et **4 sont de vraies paires** d'écarts 0,003 à 0,008, **confirmées par mpmath (dps 30)**. Comptage Backlund : déficit +3,56 avant correction, −0,44 après.
- **Limites** : un seul intervalle de 86 000 en $t$ ; $S(T)$ non traité ; le motif observé sur v13 (9 écarts juste au-dessus de 0,01) n'est pas reproduit. La validation Turing et le score LMFDB de v16 sont des artefacts d'intervalle partiel.
- **Rapport** : `analyse_problemes_v16_v17` mis à jour (§3.1, §4 ligne T1, §5), 232 lignes. Rien de commité.
- **À faire** : décider entre étendre T1 à T=5M (avec persistance) et corriger `dedupliquer()` (tolérance fine limitée à la zone de recouvrement) ; tests T2 (rayon ACB) et T3 (profilage) ; ajouter une progression dans le log des runs longs ; décisions ouvertes du 10/10 ci-dessous.

---

## 📍 Historique — résumé au 10/10/2026


**Détail complet** : suivi privé du projet (hors dépôt) · `JOURNAL.md` (entrée 2026-10-10 13h45). *Résumé volontairement sans détail d'infrastructure.*

- **Clone de secours bootable (v2.3)** : le démarrage depuis le disque externe est validé ; le clone se répare après chaque clonage (`update-grub` en chroot). Commits `01bd5b7`, `3681f19`, `bcf7f9c`.
- **Script `zeta_backup_toshiba.sh` v2.4** (`b58742f`, `bb2b5d8`) : garde-fou de sens (aucune écriture sur le clone depuis le clone), **restauration inverse** (option 8), **préparation d'un disque neuf** (option 9), **restauration d'un fichier ou dossier précis** (option 10), option `--dry-run`. Clone rafraîchi le 10/10 : 8 contrôles de bootabilité sur 8 OK.
- **Option 10 validée en réel (10/10, soir)** : dry-run (3 éléments, aucune suppression, garde-fous OK) puis restauration réelle d'un dossier de test, sans `--delete` ; fichier retrouvé et relu.
- **Non testé en réel / non confirmé** : dry-run global et dry-run de l'option 8 (exclusion `SAP*` à vérifier), option 8 réelle jamais jouée, rsync inverse complet, `grub-install`/`efibootmgr`. Aucune restauration complète sans accord explicite.
- **Branches (distant, sans `--force`)** : `Riemann_Lab_IA` et `Riemann_Lab_C` `bb2b5d8`, `main` `1c3bf29`, `Riemann_Lab_Test` `7b59bec`.
- **Constat** : une ancienne copie (antérieure à l'exclusion) de dossiers de travail hors projet existe sur le clone ; laissée en place, documentée.
- **À faire** : au prochain démarrage sur le clone, dry-run global et dry-run de l'option 8 (test de l'option 10 fait) ; suppression du dossier de test après confirmation ; rotation du jeton DNS dynamique à arbitrer ; décisions ouvertes du 06/10 ci-dessous.

---

## 📍 Historique — résumé au 06/10/2026

**Détail complet** : suivi privé du projet (hors dépôt) · `JOURNAL.md`. *Résumé volontairement sans détail d'infrastructure.*

- **Session du 06/10** : sauvegarde Proton de la nuit 03→04 validée (27 fichiers sur 27) et fichier témoin retiré ; tri des 36 fichiers non suivis **terminé et poussé le soir même** (les 26 fichiers des groupes A à I et l'archive du jour : 9 commits sur `Riemann_Lab_IA`, jusqu'à `06e2367`, et 1 commit sur `Riemann_Lab_C`, `2084ac1` ; audit global avant push : 27 fichiers audités, aucun résultat) ; alias SSH à bascule automatique maison/déplacement en place et testés dans les deux sens → [[Guide-WireGuard-Acces-Distant]] §5.1–5.2.
- **Convertisseur de transcription (06/10 soir)** : `scripts/zeta_jsonl_to_md.py`, alias `zeta-convert-jsontomd` (commit `35ad4e7`). Il transforme la transcription que Claude Code garde automatiquement (`.jsonl`) en Markdown lisible : messages et réponses conservés, sorties d'outils et raisonnement interne omis, adresses, e-mails et secrets masqués, contrôle de seconde passe qui refuse d'écrire si quelque chose subsiste ; sortie en mode 600 dans un dossier ignoré par git. Testé sur 3 sessions (la plus lourde : 11 Mo → 320 Ko). Complète `capture.sh`, qui n'enregistre que le terminal où il est lancé.
- **Alignement des 4 branches (06/10 soir, terminé et poussé, sans `--force`)** : `Riemann_Lab_IA` et `Riemann_Lab_C` sont sur `09a40a4`, `main` sur `b86cf96` (arbre identique à IA), `Riemann_Lab_Test` sur `3ca0405` (IA + 2 fichiers d'expérience propres à cette branche). `Riemann_Lab_C` avait du code absent de IA (persistance du CSV avant le rescan, scripts de run) ; IA avait l'infrastructure, les skills et la documentation : chacune a reçu ce qui lui manquait. Les gardes `.gitignore` sur les dossiers de secrets, présentes seulement sur C, ont été reportées sur IA. Audit avant chaque push : aucun résultat. **GitHub Pages est servi par `Riemann_Lab_IA` (`/docs`), pas par `main`** ; la reconstruction a été vérifiée après le push.
- **Génération des PDF corrigée (06/10 nuit)** : le script `scripts/build_pdf_riemann_CM.sh` (commit `836f873`) lisait le Markdown avec un lecteur qui ne gérait pas la largeur des colonnes : **la dernière colonne des tableaux était coupée** dans les PDF. Il utilise maintenant le lecteur `markdown` de pandoc ; comparaison avant/après sur 7 documents : aucun contenu perdu, texte restitué dans les tableaux. Les PDF déjà publiés des anciennes archives gardent le défaut tant qu'ils ne sont pas régénérés. L'archive du 06/10 est complétée (partie B, 9 pages) et poussée avec ce correctif sur les 4 branches (`c1be1b8`, `ded1b78`, `ac702b3`).
- **Dépôts publics nettoyés** : les identifiants réseau (adresses, noms de domaine dynamique, clés publiques) ont été retirés du code et du wiki, et d'une partie de l'historique, et remplacés par des marqueurs (`[IP_PC2]`, `[DDNS_PC4]`…). Les identifiants de commit ont changé : tout autre clone doit se resynchroniser.
- **RAG BrainVault** : réingéré le 04/10 (**1258 passages**, contre 838). L'embedding tourne sur le processeur ; `rag_query.py` utilise **`--k 4`** par défaut et avertit quand le prompt dépasse la fenêtre d'Ollama (4096 tokens) ; la garde de citation reconnaît les refus « non trouvé » et « pas trouvé ». Test de fumée sur 3 questions : aucune valeur inventée, mais le modèle recopie parfois un passage hors sujet.
- **Sauvegardes** : une sauvegarde « hors git » a été mise en place (les secrets restent chiffrés et manuels).
- **Skills et conventions** : `riemann-agent-bridge` et `riemann-security-review` mis à jour ; règles de collaboration ajoutées à `CLAUDE.md` ; `STACK.md` à jour.
- **À faire** : arbitrer la rotation du jeton DNS dynamique ; décider s'il faut masquer quelques identifiants de disque déjà publics ; régénérer les PDF des anciennes archives avec le script corrigé et examiner l'échec de génération d'un guide ; régénérer le plan de continuité (contenu périmé) et lever la divergence de matériel entre les schémas et `STACK.md` ; nettoyer les sauvegardes temporaires, documenter le stockage et l'ajout d'un nouveau poste.

---

## 📍 Historique — Chantier MCP OmniRoute clos (27/09/2026 soir)

**Détail complet** : `~/riemann_handoff/Handoff.md` (section REPRISE, entrée du soir) ·
`JOURNAL.md` (entrée 2026-09-27 21h30).

### Résumé

3 correctifs (Node 22 explicite, patch stdout `console.debug→console.error`,
`ensureDbInitialized()` au démarrage MCP) validés **end-to-end** via une vraie connexion
MCP de Claude Code. Backend HTTP OmniRoute (port 20128, indispensable même pour les vrais
appels de chat completion, pas seulement le monitoring) mis en service systemd `--user`
durable (`~/.config/systemd/user/omniroute.service`, créé manuellement — l'outil Write de
Claude Code est bloqué sur ce type de fichier par le classificateur de permission). Test
réel réussi : `omniroute_route_request` vers `nvidia/nemotron-3-super-120b-a12b`, réponse
correcte sur zeta(2) = π²/6. Documentation mise à jour et commitée sur `Riemann_Lab_IA`
(`3e352a3`, poussé) : `riemann-agent-bridge/SKILL.md` §1bis + `.mcp.json.example`.

Résiduel non bloquant : `403 AUTH_001 Invalid management token` sur
`get_health`/`check_quota`/`list_models_catalog` (token de gestion à régénérer via le
dashboard OmniRoute si besoin de ces outils précis) ; provider `aimlapi`/DeepSeek non
configuré (non prioritaire, contourné avec NVIDIA).

### Prochaine action

Rien en attente sur ce chantier précis. Reprise possible côté `riemann-agent-bridge` (test
Codex/Ollama réel) si besoin.

---

## 📍 Historique — Vagues V1-V3 plan de mutualisation skills/MCP (27/09/2026, plus tôt), 6 points en attente avant V4/V5

**Détail complet** : `~/riemann_handoff/Handoff.md` (section REPRISE, entrée 27/09/2026) ·
`JOURNAL.md` (entrée 2026-09-27) · document source `synthese_skills_zeta.md` (projet
claude.ai « SKILLS ZETA », copie possible `pdf/audits_skills/`).

### Résumé

4 commits sur `Riemann_Lab_IA` (`df46f82`, `9e0b203`, `5e3a44d`, `70e7463`) : V1 = `AGENTS.md`
+ `.mcp.json.example` + `handoff/` (protocole Claude Code/Codex/Ollama) ; V2 = 3 nouveaux
skills (`riemann-agent-bridge`, `riemann-literature-scout`, `riemann-statistics-gue`) ; V3 =
mise à jour `riemann-code-review` (§8, cache RS `log_n_cache`/`isqrt_n_cache` confirmé actif
v13/prod) et `riemann-security-review` (§8, sécurité MCP). 7 skills au total, rien supprimé,
cœur de calcul non touché. 6 points en attente d'arbitrage hprzeta : réingestion RAG
BrainVault, « cerveau autonome zêta », anomalie 63 zéros MARGE 10.0 vs 2.0, puis Vagues V4
(tests/CI) et V5 (réorganisation `phase-c-illinois`/`CLAUDE.md`/scripts) — **aucune des deux
sans confirmation explicite préalable**.

### Prochaine action

Attendre l'arbitrage de hprzeta sur les 6 points ci-dessus avant de lancer V4 ou V5. Le gate
empirique T=100k `MARGE_SECURITE` (résumé archivé ci-dessous) reste par ailleurs toujours en
attente, indépendamment de ce chantier skills.

---

## 🗄️ Historique — Sémantique MARGE_SECURITE + git blame + R6 précision (13/09/2026, suite), gate T=100k pas encore lancé

**Détail complet** : `~/riemann_handoff/Handoff.md` (section REPRISE, entrée 13/09/2026
suite) · `JOURNAL.md` (entrée 2026-09-13 suite) · rapport source
`rapports/marge_securite_et_precision_2026-09-12.md` (dépôt de code, branche
`Riemann_Lab_C`, **non commité**).

### Résumé

Investigation lecture seule (verrou moteur durci — aucune constante de calibration ni
fichier du cœur de calcul modifié) confrontant `MARGE_SECURITE` à son historique git. **10.0
est la seule valeur avec une trace de validation empirique** (`bbb8a6f`→`00abe5c`, 0
manquant sur 3 zones + pivot réel PC1+PC2, puis v16 prod T=100k Turing COMPLET/LMFDB 20/20).
**3.0 a été testée spécifiquement et trouvée insuffisante** (`a04ea1f`, T≈4,86M) — la
croyance « 3.0 = validé » (CLAUDE.md racine + les 2 documents du LAB, cf. audit ci-dessous)
est donc contredite par git lui-même, pas seulement périmée. R6 : précision Arb fixe 64
bits documentée, écart max mesuré 1,455e-11 en production (t=10⁵). Le document ne tranche
pas 3.0 vs 10.0 — un **gate empirique T=100k reste à lancer** pour objectiver le surcoût
réel avant tout rerun T=5M.

### Prochaine action

Lancer le gate empirique T=100k (prompt dédié, pas encore fourni par hprzeta) pour comparer
concrètement le coût de `MARGE_SECURITE=10.0` avant toute décision sur le rerun T=5M. Les 5
actions de l'audit du 12-13/09 (section ci-dessous) restent par ailleurs en attente,
notamment corriger la doc `MARGE_SECURITE` une fois la valeur de référence confirmée par ce
gate.

---

## 🗄️ Historique — Audit lecture seule des recommandations IA externes (12-13/09/2026)

### Résumé

Audit lecture seule (aucune écriture de code, aucun commit) confrontant au code réel de
`compute_zeros_v16.py` les recommandations de 3 IA externes (DeepSeek/Kimi/Grok) puis de 2
documents complémentaires du LAB (`Recommandations_LAB_et_prompt.md`,
`Formation_Zeta_HR_Riemann_Lab.pdf`). Pipeline de production confirmé = `compute_zeros_v16.py`
(Hardy Z/Arb, Turing-Backlund loggé, N(T) correct). Matrice de 24+30 règles : la plupart déjà
faites ou hors périmètre étape 1 ; principale découverte = `MARGE_SECURITE=3.0` encore
documenté (CLAUDE.md racine + les 2 nouveaux documents) alors que **10.0** est la valeur
active dans le code — dette de documentation, **pas** un risque de calcul actif (le
diagnostic du déficit de zéros n'en dépend plus depuis le 06/09, voir plus bas).

### Prochaine action (5 propositions du rapport, à valider individuellement)

1. R4 — journal de calibration complet (exposer `MARGE_SECURITE` dans le log/CSV v16).
2. Corriger la doc `MARGE_SECURITE` (CLAUDE.md racine + les 2 documents externes, dont le
   prompt « prêt à coller » qui réinjecterait `3.0` s'il est réutilisé tel quel).
3. Script de validation échantillonnée R1 (équation fonctionnelle, dps=30, N points).
4. Rerun T=5M avec Turing complet + rapport de recoupement (R2+R8), à articuler avec le
   test discriminant N vs R(t) du chantier déficit (voir plus bas, section 06/09).
5. Nettoyer `T_SEUIL_ILLINOIS_C=300` (CLAUDE.md racine, obsolète depuis v12) et le
   `git add -A` résiduel dans `scripts/push_phase0_complete.sh:36`.

### Reprises dormantes (non liées à l'audit, toujours valides)

`v17 — Odlyzko-Schönhage` (long terme, non commencé, voir `STACK.md`) ; Anthropic Skilljar
(Claude Code 101 → MCP → Subagents → Agent Skills, non commencé) ; régénération clé
WireGuard PC4 + token DuckDNS (action hprzeta hors Claude Code, en attente de longue date).

### 📚 Rattrapage 16/08 → 12/09/2026 (résumé condensé, détail → `JOURNAL.md`)

- **06/09/2026 — Diagnostic définitif du déficit de zéros T=5M, chantier clos côté
  diagnostic.** L'explication historique « paires de zéros enjambées par la grille »
  (répétée depuis v13, y compris dans les entrées historiques ci-dessous et l'ancien
  `STACK.md`) est **invalidée** (test A/B + triple expertise mathématique,
  $M_1\approx0{,}08$ attendu contre 96-177 observés). **Cause retenue : fragilité de
  Riemann-Siegel tronquée à bas $t$** ($N=\lfloor\sqrt{t/2\pi}\rfloor$ petit).
  **Non-menace pour l'HR.** Reste ouvert : test discriminant canal $N$ vs canal $R(t)$
  (léger, non exécuté), v17 (long terme). Détail : `JOURNAL.md` 2026-09-06,
  `Formules_zeta.md` §33.
- **05/09/2026** — Accès distant en déplacement : cause = Proton VPN (bloque l'IPv6
  nécessaire à WireGuard), pas l'opérateur mobile ; `wg_auto.sh` v2.
- **12/09/2026** — Rendu KaTeX cassé sur tout le wiki (68 pages) : 4 causes racines
  identifiées et corrigées, 8 commits, règle permanente ajoutée à `STACK.md`.
- **23/08/2026** — Session réseau : IP fixe PC2/PC3, nettoyage PC2.
- **16-18/08/2026** — Crash matériel isolé PC4 → migration vers Compaq CQ58 (même
  hostname/IP/rôle `zeta-secure`) ; pipeline backup rclone PC3→ProtonDrive réparé ;
  investigation intensive du déficit de zéros (invalidation initiale de « paires
  enjambées », confirmée définitivement le 06/09) — détail dans les sections
  historiques ci-dessous.

---

## 🗄️ Historique (clos) — Fusion Guide-Linux-Commandes.md (15-16/08/2026)

### Ce qui a été fait

- Lu `~/Téléchargements/Ajout-Guide-Linux-Commandes-20260815.md` (10 sous-thèmes
  issus d'une session d'administration à distance du 15/08/2026 : SSH+doas piège
  TTY, OpenBSD syspatch/pkg_add, apt PC2/PC3, users cluster vs `hprzeta`,
  désactivation auto-login, prompt ksh PS1, aide-mémoire vi, `pkill -t` par
  console, `shutdown -p`/`reboot` OpenBSD, consoles virtuelles) et le
  `Guide-Linux-Commandes.md` actuel du wiki.
- **Fusionné sans duplication** dans les sections existantes appropriées :
  - §4 SSH : nouvelle sous-section « SSH à distance avec doas/sudo — piège du
    TTY » (`ssh -t` obligatoire, piège `ssh doas host "..."` interprété comme
    hostname).
  - §6 OpenBSD : enrichi « Droits et sudo » (renvoi croisé vers §4), « Patches de
    sécurité » (`syspatch -l` historique, distinction avec `-c`), « Paquets »
    (`pkg_add -u -n` dry-run, `pkg_add -u`) ; **4 nouvelles sous-sections**
    ajoutées en fin de §6 : Prompt ksh (`PS1`, piège apostrophe AZERTY), Arrêter
    un process lié à une console (`pkill -t ttyC0`), Extinction/redémarrage
    propre (piège pile CMOS morte PC3/PC4), Consoles virtuelles.
  - Tableau « Leçons importantes apprises » : 3 nouvelles lignes (doas/hostname,
    apostrophe AZERTY, CMOS morte).
- **3 nouvelles sections numérotées créées** en fin de guide : §23 (apt — mise à
  jour à distance PC2/PC3), §24 (Cluster — users locaux vs `hprzeta`,
  désactivation auto-login), §25 (vi — aide-mémoire minimal).
- Aucun contenu existant supprimé, format du guide conservé (blocs bash,
  tableaux, notes ⚠️/💡).
- En-tête et pied de page du guide resynchronisés : MAJ 2026-08-15, **1316
  lignes** (recompté via `wc -l` après fusion).
- Diff vérifié avant commit (`git diff --stat` → 244 insertions, 2 lignes
  modifiées, 0 suppression).
- Commit `166b7ba` (« docs(guide-linux): fusion commandes session 15/08 »),
  poussé sur `origin/master` (dépôt wiki, pas le dépôt de code).
- Fichier temporaire `~/Téléchargements/Ajout-Guide-Linux-Commandes-20260815.md`
  supprimé après confirmation de la fusion.

### Prochaine action

Aucune sur ce chantier — clos. Reprises possibles (inchangées depuis la session
précédente) : décision sur la suite du run T=5M v15 (voir chantier
« Run T=5M v15 arrêté » ci-dessous), `v17 — Odlyzko-Schönhage` (piste long terme,
non commencée, voir `STACK.md`), ou Anthropic Skilljar (Claude Code 101 → MCP
intro/avancé → Subagents → Agent Skills, pas commencé).

---

## ✅ Harmonisation doublons + liens explicatifs site v1→v16 (09/08/2026)

### Ce qui a été fait

- **Recensement des fichiers dupliqués** dans tout le projet (pas seulement
  `Formules_zeta.md`/`Bibliotheques.md`) : wiki, `docs/`, `.claude/skills/riemann-lab/
  references/`, `skills_export/`, `pdf/optimisation/`, racine repo. 12 groupes de
  doublons identifiés, dont 3 orphelins (à supprimer) et 2 brouillons distincts
  (renommés plutôt que fusionnés à tort).
- **Fusion `Formules_zeta.md`** : le wiki avait l'historique complet §18→§30 mais pas
  la section v16 ; ajout du §31 (`acb_dirichlet_hardy_z` précision fixe), puis
  propagation de la version fusionnée vers `docs/`, `.claude/skills/`, `skills_export/`.
  `Bibliotheques.md` était déjà à jour côté wiki (§18 v16 présent) → simple propagation.
- **Suppressions** (après vérification qu'aucun contenu unique n'était perdu) :
  `JOURNAL.md` racine (la seule section absente du wiki — diagnostic pipeline v4.1
  du 03/06 — a été réintégrée dans `Riemann_Lab.wiki/JOURNAL.md` avant suppression,
  conformément à la règle CLAUDE.md « JOURNAL.md vit uniquement dans le wiki ») ;
  `handoff/Handoff.md` (orphelin hors-git, périmé depuis le 13/06, le canonique est
  `~/riemann_handoff/Handoff.md`) ; `docs/phase-c-illinois-SKILL.md` (skill mal placé
  dans le dossier du site public, périmé).
- **Règle permanente « fichiers dupliqués »** ajoutée dans ce fichier (§ Contraintes
  actives, ci-dessous) et dans `STACK.md` (§ Contexte général).
- **Site public (`docs/index.html`)** — tableau de progression v1→v16 :
  - Colonne **« Formule principale »** : chaque terme clé (Z(t), Illinois bracket,
    N(T), `arb_fpwrap`, cache RS, `SEUIL_1NEWTON`, `acb_dirichlet_hardy_z`, etc.) est
    désormais un lien discret (`.formula-link`, soulignement pointillé) vers la
    section pertinente de `Formules_zeta.md` ou `Bibliotheques.md` sur le wiki public
    — 14 liens, ancres vérifiées une par une en direct (pas devinées).
  - Nouvelle colonne **« Analyse »** : lien vers le rapport `analyse_problemes_vN_
    vN+1` correspondant à la transition depuis chaque version, quand il existe
    (10 liens) ; « — » sinon, pas de lien mort inventé (v1→v2, v12→v13, v14→v15,
    v15→v16 sans rapport dédié). `v13` pointe vers `analyse_problemes_v13_v15`
    (couvre aussi v14). `v16` pointe vers le rapport de synthèse global `v1_v16`.
- **Bug détecté par hprzeta puis corrigé** : les liens v2→v3 et v3→v4 pointaient vers
  des pages wiki (`analyse_problemes_v2_v3_phase0`, `analyse_problemes_v3_v4`) qui
  n'ont **jamais existé sur le wiki** (uniquement en PDF dans `pdf/optimisation/`,
  confirmé via `git ls-tree origin/master`). GitHub redirige silencieusement une page
  wiki inexistante vers la page Home (HTTP 200, pas d'erreur visible) — piège détecté
  en comparant le `<title>` de chaque page testée à celui d'une page témoin
  délibérément inexistante. Remplacés par des liens directs vers les PDF sur GitHub
  (dépôt public, `blob/main/pdf/optimisation/...`, testés HTTP 200). Les 8 autres
  liens de la colonne Analyse ont été testés un par un et confirmés valides.
- **Synchronisation des 4 branches + wiki, vérifiée en ligne (1er cycle)** :
  `Riemann_Lab_C` (`d99d7a1`→`e1ffb58`, 5 commits) poussé, puis fast-forward vers
  `Riemann_Lab_IA` (`591033d..e1ffb58`), merge propre vers `main` (`14fb00a..ef488c9`),
  merge propre vers `Riemann_Lab_Test` (`9ad2982..494bb3d`) — aucun conflit sur les 3
  merges. Wiki poussé séparément (`fb18bcc`, `master`). Build GitHub Pages suivi
  jusqu'à `status: built` puis site public re-fetché en direct pour confirmer la
  présence réelle de la colonne Analyse (14 `formula-link` + 10 `analyse-link`
  comptés dans le HTML servi).
- **Changement de stratégie « colonne Analyse » demandé par hprzeta** (même session,
  après retour terrain sur le lien mort v2→v3) : uniquement des liens PDF, plus de
  liens wiki, pour fiabilité — un lien wiki peut sembler exister alors que GitHub
  redirige silencieusement vers Home. Vérification préalable : les PDF ne sont
  accessibles publiquement que via le dépôt GitHub public (`pdf/optimisation/`,
  poussé sur les 4 branches) — pas de lien Proton Drive public (Proton Drive = backup
  privé `rclone` uniquement), pas de copie systématique dans `docs/`. 9 des 10 rapports
  liés existent en PDF → migrés vers `github.com/.../blob/main/pdf/optimisation/
  NOM.pdf`, chacun testé individuellement (HTTP 200, en-tête `%PDF`, taille en octets
  identique au fichier local). **Exception : `v7→v8` n'existe qu'en page wiki**
  (jamais généré en PDF) — flaggé avant d'agir, hprzeta a tranché : garder le lien
  wiki pour ce seul cas plutôt que supprimer l'info ou en générer un artificiellement.
- **Synchronisation des 4 branches + wiki, vérifiée en ligne (2ᵉ cycle)** :
  `Riemann_Lab_C` (`c1519f6`) → fast-forward `Riemann_Lab_IA` (`e1ffb58..c1519f6`) →
  merge `main` (`ef488c9..a6984f2`) → merge `Riemann_Lab_Test` (`494bb3d..6c4809f`),
  aucun conflit. Build GitHub Pages suivi jusqu'à `status: built` (commit `c1519f6`)
  puis site re-fetché : 9 liens PDF confirmés présents, seul `v7→v8` reste en wiki.
- **Vérification des liens depuis `Formules_zeta`/`Bibliotheques`** (demande hprzeta) :
  les 16 ancres de la colonne Formule principale comparées directement aux
  `href="#..."` réels générés par GitHub sur les deux pages (pas seulement "la page
  existe"). Piège méthodologique repéré et évité : les vrais `id` HTML portent un
  préfixe `user-content-` que GitHub résout côté client — chercher un `id` sans ce
  préfixe donne un faux négatif. Les 16 ancres confirmées exactes.
- **2 doublons orphelins trouvés dans `docs/pdf/`** (hprzeta a signalé une fausse
  alerte de "PDF manquants" ; vérification MD5 a montré que `docs/pdf/analyse_v6_v7.
  pdf` et `docs/pdf/analyse_v8_v9.pdf` étaient des copies octet pour octet
  identiques à des fichiers déjà présents et déjà utilisés sous le bon nom dans
  `pdf/optimisation/` — `v8→v9` n'avait jamais été cassé, et `v6→v7` n'a pas de
  ligne dans le tableau). Doublon manqué au recensement initial du Chantier 1 —
  supprimés (`docs/pdf/` maintenant vide et retiré). Commit `467508f`, 3ᵉ cycle de
  sync 4 branches (`a6984f2..a2b68ea` main, `6c4809f..99100ab` Test).
- **Génération de `analyse_problemes_v7_v8.pdf`** (demande explicite hprzeta —
  convertir le wiki plutôt que garder l'exception) : `scripts/build_pdf_riemann_CM.
  sh` (LuaTeX + Computer Modern, moteur identique aux 9 autres rapports, confirmé
  via `pdfinfo Producer`). Piège rencontré : un caractère `→` dans un span de code
  inline (`` `prec_fast=64 bits → 1 limbe` ``) faisait planter LuaLaTeX
  (`\lstinline` ne gère pas les flèches Unicode en mode verbatim) — corrigé en `->`
  uniquement dans une copie temporaire utilisée pour la conversion, source wiki
  non modifiée. PDF placé dans `pdf/optimisation/` (pas `docs/`, cohérent avec les
  9 autres), lien basculé du wiki vers ce PDF. **Colonne Analyse : 100% PDF, 0
  exception restante.** Commit `9a66372`, 4ᵉ cycle de sync 4 branches
  (`a2b68ea..5df1c27` main, `99100ab..d49fc89` Test).
- **Vérification exhaustive finale** (demande hprzeta, ligne par ligne v1→v16) :
  les 24 liens du tableau (14 Formule principale + 10 Analyse) testés
  individuellement — ancres wiki vérifiées par comparaison exacte aux `href="#..."`
  de GitHub, PDF vérifiés HTTP 200 + en-tête `%PDF` + taille en octets exacte.
  Aucun lien mort restant.
- **Vérification des colonnes Algorithme clé / Gain** (demande hprzeta) contre
  `STACK.md` (table Progression T=100k) et `Formules_zeta.md` §24 : 13/14 lignes
  exactes, **2 erreurs trouvées sur v8** — Algorithme clé disait « 64→80 bits »
  au lieu de « **116→80 bits** » (confirmé par `Formules_zeta.md:1369` ET
  `STACK.md:391`, même formulation « ×1.06 vs 116 bits ») ; Gain affichait « — »
  alors que `STACK.md:391` documente explicitement « ×1.06 vs v7 » (aucune raison
  de le masquer, v10/v13 affichent des gains tout aussi faibles). Corrigé sur
  confirmation hprzeta. Commit `17c54cf`, 5ᵉ cycle de sync 4 branches
  (`5df1c27..43bd611` main, `d49fc89..7bec9de` Test).
- **Vérification des colonnes Temps / Ver.** (demande hprzeta) : Temps 14/14
  exactes (recoupement zéros÷durée pour v7-v16, confirmation croisée 4 sources
  indépendantes pour v15/v16 — 517 z/s et 1407 z/s exacts, pas de simple arrondi).
  Ver. : 3 versions absentes du tableau — `v4` (défaillant, 5 erreurs
  architecturales documentées, immédiatement remplacé par v4.1 : exclusion
  légitime) et `v11` (~~aucune trace nulle part dans le wiki~~ [corrigé le 11/11/2026 : décrite dans `analyse_problemes_v10_v12` §2] — planifié
  « cache scan→Brent » mais jamais implémenté, directement remplacé par v12 :
  exclusion légitime) sont des exclusions justifiées ; mais **`v6` était un
  jalon réel et validé** (`STACK.md:389` — 130 min, 138 069 zéros, 0 manquant ✅,
  commit `b676e88`, même lignée que v7/v8 selon `STACK.md:227`) — révélé par le
  fait que la ligne v7 référence déjà « ×4.2 vs v6 » sans que v6 existe dans le
  tableau. **Ligne v6 ajoutée** entre v5 et v7 (sur confirmation hprzeta), lien
  Formule principale vers `Formules_zeta` §23 (STEP adaptatif, seule section
  documentant `STEP=0.010`), lien Analyse vers `pdf/optimisation/
  analyse_problemes_v6_v7.pdf` — **le fichier même dont le doublon `docs/pdf/`
  avait été nettoyé plus tôt dans la session**, jamais utilisé jusqu'ici faute
  de ligne v6. Testé HTTP 200 + `%PDF` + taille exacte. Tableau désormais **15
  lignes**. Commit `56bd559`, 6ᵉ cycle de sync 4 branches
  (`43bd611..e984349` main, `7bec9de..c59d7ce` Test).

### Prochaine action

Aucune sur ce chantier — clos, code ET site public à jour et vérifiés en ligne.
Reprises possibles : décision T=5M v15 (toujours ouverte, voir chantier ci-dessous,
accélérée par v16 si repris), ou `v17 — Odlyzko-Schönhage` (piste long terme, non
commencée, voir `STACK.md`).

---

## ✅ v16 intégrée en production (Z_arb précision fixe) + abandon multi-IA (08/08/2026)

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

### Suite investiguée (08/08/2026, après-midi/soir) — mécanisme `arb_fpwrap` compris et piste chiffrée

Investigation menée directement dans une session claude.ai (pas d'API tierce, conforme à
la décision d'abandon multi-IA ci-dessus) :

- **Mécanisme réel de `arb_fpwrap_cdouble_hardy_z` confirmé depuis le code source FLINT**
  (`src/arb_fpwrap/fpwrap.c`, version exacte de la `.so` runtime identifiée : **FLINT
  3.3.1** via le symbole `flint_version`) : boucle d'escalade `wp=64` puis doublement
  (64→128→256→…→8192 bits max avec `flags=0`), recalcul COMPLET à chaque niveau, jusqu'à
  certifier une précision **~1e-16** (accuracy « double complet ») — largement plus que
  notre besoin réel (**tolérance 1e-12, ~40 bits**). `flags=0` (déjà utilisé en
  production) est la variante la MOINS chère de l'API `fpwrap` — **aucun gain possible en
  jouant sur `flags` seul**, cette piste précise est une impasse confirmée.
- **Levier réel identifié et testé** : fonction bas niveau `acb_dirichlet_hardy_z(res, t,
  G, chi, len, prec)` — précision **fixe explicite, UN SEUL calcul, pas d'escalade**.
  Nécessite `dirichlet_group_t`/`dirichlet_char_t` (init une fois par worker, q=1 =
  caractère principal = zêta pure, pattern confirmé sur le test officiel FLINT
  `acb_dirichlet/test/t-hardy_z.c`).
- **Headers FLINT 3.3.1 vendorisés** (`c_modules/flint-headers-3.3.1/`, commit `95ea6ff`,
  Riemann_Lab_C) — 23 headers (276 Ko) extraits par fermeture transitive réelle
  (`gcc -M`), PAS via `apt` (`libflint-dev` système = 3.0.1, ABI incompatible avec la
  `.so` runtime 3.3.1 pour `dirichlet_group_t`/`dirichlet_char_t`, types activement
  modifiés entre versions FLINT — risque de corruption mémoire silencieuse).
- **Prototype `illinois_refine_arb_lowprec` écrit et testé** (scratchpad de session, PAS
  ENCORE dans le repo — en attente de la décision de précision ci-dessous) : même
  architecture 2-phases que la production, Phase 2 utilise `acb_dirichlet_hardy_z` à
  précision fixe au lieu de `arb_fpwrap`. Balayage sur les 300 brackets (`c_modules/
  brackets.json`) :

  | precision | ms/appel | gain vs production | écart vs production |
  |---|---|---|---|
  | 24 bits | 0,254 | 11,95× | dégradé (3,1e-09) |
  | 32 bits | 0,284 | 10,69× | dégradé (1,0e-12) |
  | 40 bits | 0,330 | 9,20× | dégradé (2,3e-15) |
  | **48 bits** | **0,345** | **8,82×** | **0,000 — identique bit-à-bit** |
  | 53 bits | 0,426 | 7,14× | identique |
  | **64 bits** | **0,529** | **5,75×** | **identique** |
  | 128 bits | 2,518 | 1,21× | identique |

  À partir de **48 bits**, résultat rigoureusement identique à la production sur les 300
  brackets synthétiques (t~500-150000).

**Décision hprzeta (08/08 soir) : précision retenue = 64 bits** (coïncide avec
`WP_INITIAL` de `arb_fpwrap` lui-même — marge ~7 décimales au-dessus du besoin théorique
~40 bits pour tol=1e-12, contre ~2,4 décimales à 48 bits ; le delta de gain ×8,82 vs
×5,75 jugé secondaire face au risque d'un cas limite non couvert par les 300 brackets
testés).

### ✅ Validation sur run réel T=10000 (08/08/2026 soir) — PASSE

Plan exécuté intégralement, `illinois_arb.c`/`illinois_arb.so`/`compute_zeros_v15.py` de
production **non modifiés** (`git status` vérifié vide sur ces 3 fichiers) :

- Nouveaux fichiers isolés : `c_modules/illinois_arb_lowprec.c` (+`.so`, précision en
  paramètre runtime) et `compute_zeros_v15_test_lowprec.py` (copie quasi à l'identique du
  worker de production, diff minimal marqué `### LOWPREC ###`, précision fixée à 64 bits).
- Smoke test T=1000 puis run réel **T=10000** (workflow turbo standard,
  `zeta_turbo_on.sh`/`off.sh` — sudoers NOPASSWD, aucune intervention manuelle requise),
  et run de **production T=10000 en comparaison directe** (mêmes segments, même STEP,
  `compute_zeros_v15.py` invoqué tel quel via `--t-min/--t-max`, pas modifié) :

  | | Production (`arb_fpwrap`) | Test lowprec (64 bits) |
  |---|---|---|
  | Zéros trouvés | 10 142 | 10 142 (identiques) |
  | Turing-Backlund | ✅ COMPLET | ✅ COMPLET |
  | LMFDB (20 premiers) | 20/20 < 1e-9 | 20/20 < 1e-9 |
  | Durée run total | 20,2 s | **10,2 s** |
  | Vitesse | 501,12 z/s | **992,13 z/s** |
  | **Gain bout-en-bout** | — | **×1,98** |

  Écart avec le ×5,75 mesuré sur les 300 brackets isolés : la phase Illinois (`arb_C`)
  ne représente que **76,9 % du temps mur total** du run réel (profil détaillé production :
  124,44s cumulés / 10 130 appels = 12,28 ms/appel) — le reste (détection `scan_arb`,
  petits t, Turing, overhead multiprocessing) est identique entre les deux runs et ne
  bénéficie pas de l'optimisation. **×1,98 est le chiffre honnête à retenir pour
  Objectif 2** (pas le ×5,75, qui isolait artificiellement la seule phase Illinois).

### ✅ INTÉGRÉ EN PRODUCTION — v16 (08/08/2026, décision hprzeta : « décide si on intègre »)

Décision : **oui, intégrer**, en suivant le protocole de validation standard du projet
(même exigence que v12→v15 : T=100k COMPLET + LMFDB 20/20 avant d'adopter une version).

- `illinois_arb.c` modifié en place (convention du projet — v12→v15 déjà toutes dans ce
  fichier) : `Z_arb` réécrit avec `acb_dirichlet_hardy_z` + `dirichlet_group_t`/`chi`
  trivial (init statique par worker), précision fixe 64 bits.
- `Makefile` : `-I flint-headers-3.3.1` ajouté à la cible `illinois_arb.so`.
- `compute_zeros_v16.py` créé (nouveau fichier, convention du projet — un fichier par
  version), copie de v15 avec docstring mis à jour.
- **Revalidé à T=100000** (le vrai protocole d'acceptation Objectif 2, au-delà du
  T=10000 du prototype) :

  | | v15 (référence) | **v16 (intégré)** |
  |---|---|---|
  | Zéros trouvés | 138 069 | **138 069 / 138 069** (exact, Weyl) |
  | Durée | 4,4 min | **1,6 min (98,1s)** |
  | Vitesse | 517 z/s | **1407 z/s** |
  | Turing-Backlund | COMPLET | ✅ **COMPLET** |
  | LMFDB | 20/20 | ✅ **20/20 < 1e-9** |

  **Gain réel à T=100k : ×2,75** (supérieur au ×1,98 mesuré à T=10000 — la phase Illinois
  pèse une part croissante du temps mur à mesure que T augmente). **Objectif 2 (T=100k
  < 5 min) largement dépassé : 1,6 min.**

- Commit `00abe5c` (`Riemann_Lab_C`, illinois_arb.c + Makefile + compute_zeros_v16.py),
  `STACK.md` + skills (`phase-c-illinois`, `riemann-lab`) mis à jour et synchronisés
  (règle de double mise à jour, `c_modules/CLAUDE.md`).
- Fichiers de prototype (`compute_zeros_v15_test_lowprec.py`, `illinois_arb_lowprec.c/.so`,
  commit `eea9d9f`) conservés comme trace de la validation isolée, désormais historiques.

### ✅ Documentation publique mise à jour (08/08/2026, nuit) — publication complète

Suite à l'intégration, demande hprzeta de mettre à jour toute la documentation
publique/externe (pas seulement le code et le wiki interne) :

- **Site GitHub Pages** (`docs/index.html`, `Riemann_Lab_IA`) : tous les chiffres v15
  remplacés par v16 (badge hero, tableau T=100k, 5 cartes stats, grille progression
  v1→v16, tableau algorithme détaillé, 3 cartes de synthèse, vitesse cluster PC1,
  footer) — vérifié qu'aucune mention orpheline de « version actuelle = v15 » ne
  subsiste (seules les lignes historiques v15 dans les tableaux, correctement
  attribuées, restent).
- **Guides wiki** : `Guide-Linux-Commandes.md` §21 (`perf record`/`report` — sudo
  paranoid=4, piège segfault `ctypes.c_char_p` vs `char[]`) et §22 (compiler FLINT
  depuis les sources — `./configure`, dépendance `m4`, extraction headers minimale
  via `gcc -M`). `Bonnes-Pratiques-Claude-Code.md` : nouvelle section « Workflow de
  validation avant intégration production » (isolation stricte → run réel modeste →
  décision explicite → intégration convention projet → revalidation protocole
  standard) — capture la méthode suivie pour v16 comme pratique réutilisable.
- **`Bibliotheques.md`** (page wiki publique, distincte de la copie skill) §18 :
  mécanisme `arb_fpwrap` documenté en détail, `acb_dirichlet_hardy_z`, nouvelle
  dépendance headers FLINT vendorisés, choix de précision, résultats.
- **Rapport de synthèse `analyse_problemes_v1_v16.md` + PDF** (8 pages, généré via
  `scripts/build_pdf_riemann.sh`, format aligné sur les rapports précédents) :
  trajectoire complète v1→v16 (chaque transition majeure résumée, v15→v16 développée
  en détail), tableau récapitulatif global, section Questions ouvertes. **Poussé sur
  Proton Drive** (`protondrive:hprzeta/Riemann_Lab/backup/pdf/optimisation/`, même
  emplacement que les rapports précédents).
- Commits : `591033d` (`Riemann_Lab_IA` — site + PDF), `2bc997c` (wiki — guides +
  Bibliotheques + rapport source). **4 branches re-synchronisées** une seconde fois
  ce soir (après l'intégration v16, puis après cette publication) — `main` `14fb00a`,
  `Riemann_Lab_Test` `9ad2982`, `Riemann_Lab_C` `51205e2`, toutes à jour avec
  `Riemann_Lab_IA`.

**Prochaine action prioritaire :** aucune sur ce chantier — clos, code ET
documentation publique à jour. Reprises possibles : décision T=5M (toujours ouverte,
voir ci-dessous, désormais accélérée par v16), ou `v17 — Odlyzko-Schönhage` (piste
long terme, non commencée, voir `STACK.md`).

---

## ✅ Découverte annexe RÉSOLUE — `illinois_arb.so` à 17/20 sur `test_illinois_arb.py` (08/08/2026)

**Distinct de la piste d'optimisation ci-dessus — pas introduit par ce travail, préexistant
dans la production actuelle. Confirmé SANS IMPACT sur le pipeline réel (voir résolution
en bas de section).**

En validant le prototype `illinois_refine_arb_lowprec` contre `test_illinois_arb.py`
(20 premiers zéros LMFDB, tolérance 1e-8), découverte que **la production
`illinois_arb.so` elle-même obtient 17/20**, pas 20/20 comme l'affirme le docstring du
test et la documentation de session antérieure. Les 3 échecs (`t=14,13` / `21,02` /
`25,01`, erreurs 2,8e-08 à 7,0e-08) sont exactement les zéros à **t < 300** — cohérent
avec le seuil déjà documenté `T_SEUIL_ILLINOIS_C = 300.0` (RS a besoin de N≥7 termes,
fallback mpmath légitime en dessous, cf. `CLAUDE.md` racine).

**Confirmation que ce n'est pas un bug introduit aujourd'hui :** `illinois_refine_arb_lowprec`
(prototype) reproduit ces 3 échecs **à l'identique bit-à-bit** avec `illinois_refine_arb`
(production) — les deux implémentations sont rigoureusement équivalentes sur ce test.

**✅ Résolu (08/08 soir, run T=1000 puis T=10000) :** `compute_zeros_v15.py` route bien
`t < T_SEUIL_PETIT_T = 65.0` via un chemin séparé (`arb_hardy_z` + `mpmath.fp.findroot`,
pas `illinois_refine_arb`) — confirmé par les runs réels : **LMFDB 20/20 < 1e-9** à
chaque fois (T=1000 et T=10000), y compris les 3 zéros `t<300` qui échouaient en appel
isolé. Le 17/20 de `test_illinois_arb.py` est donc bien **un faux problème du test
isolé** (il appelle `illinois_refine_arb` directement sur des brackets `t<65`, un chemin
que le pipeline réel n'emprunte jamais) — pas une régression de production. Sujet classé,
aucune action requise. Le docstring de `test_illinois_arb.py` reste néanmoins inexact
(affirme 20/20) — correction mineure possible mais non prioritaire.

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
| v12 | 9.2 min | 250 z/s | COMPLET ✅ | 20/20 | `f0e8430` | Illinois Z_rs_double + 2 Newton Arb |
| v13 | 8.50 min | 271 z/s | COMPLET ✅ | 20/20 | `77efd10` | T_SEUIL=65, TOL 1e-12 |
| v14 | 7.7 min | 299 z/s | COMPLET ✅ | 20/20 | `d4b3611` | + cache log_n/isqrt_n 33 KB |
| **v15** ⭐ | **4.4 min hors rescan** | **517 z/s** | **COMPLET ✅** | **20/20** | `adf5d2a` | + SEUIL_1NEWTON=20k |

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

> 📌 **Note du 11/11/2026** — état du 04/07/2026, section conservée telle quelle (historique). Chiffre révisé : **97 manquants** retrouvés et fusionnés le 05/11/2026 (10 016 474 zéros, Turing complet) ; cause mesurée : 84 vraies paires supprimées par `dedupliquer(0,01)` + 13 zéros isolés (voir `JOURNAL.md` 2026-11-05).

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
- **Fichiers dupliqués (wiki / `pdf/cours` / `.claude/skills`) : vérifier la synchronisation
  AVANT de travailler dessus.** Voir règle détaillée ci-dessous.

### 🔁 Règle permanente — fichiers en plusieurs copies

> À chaque session, si un fichier existe en plusieurs copies dans le projet (wiki,
> `pdf/cours`, `.claude/skills`, `docs/`, `skills_export/`, racine repo…), **vérifier
> que toutes les copies sont synchronisées sur la version la plus récente avant de
> travailler dessus.** Ne jamais laisser une divergence de version entre copies d'un
> même fichier. Comparer par date de dernier commit git (`git log -1 --format=%ai --
> <fichier>` sur le dépôt concerné — le wiki est un dépôt séparé), pas par mtime disque.
> En cas de contenu réellement divergent (pas juste un arrêt dans le temps), fusionner
> plutôt qu'écraser. Cas traité en détail : session 09/08/2026, chantier « harmonisation
> des doublons » (`Formules_zeta.md`, `Bibliotheques.md`, `Bonnes-Pratiques-Claude-Code.md`,
> `Guide-Git-GitHub.md`, `JOURNAL.md` racine supprimé après fusion dans le wiki).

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

*Handoff.md · MAJ 2026-12-12 (soir) · 1082 lignes — historique : voir JOURNAL.md · 8 décembre 2026 (durée v12 à T=100 000 recalée sur le journal)*
