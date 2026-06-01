# Bonnes Pratiques Claude Code — Riemann_Lab
> Auteur : hprzeta · Mis à jour : **1ᵉʳ juin 2026** — enrichi après les sessions v4.1 et nettoyage wiki

---

## 🎯 Comprendre les DEUX compteurs de consommation

C'est la confusion n°1. Il y a deux choses **différentes** à surveiller :

### 1. Les fenêtres de plafond (5h / 7d)
Affichées en bas de Claude Code :
```
5h[ 18% ] ⏱4h18m | 7d[ 21% ] ⏱3d13h | Sonnet 4.6 (26.0k/200.0k)
```
- `5h[ XX% ]` = part de ton quota Claude Pro consommée sur la fenêtre glissante de 5h
- `7d[ XX% ]` = idem sur la semaine
- `⏱` = temps avant le prochain reset de la fenêtre
- Ces compteurs limitent **combien tu peux travailler** dans la journée/semaine

### 2. Le contexte / auto-compact (le plus important pour la qualité)
Affiché soit comme `XX% context used` (en bas à droite), soit comme
`(XX.0k/200.0k)` à côté du modèle.
- C'est la **mémoire de travail** de Claude Code dans la session en cours
- À ~200k tokens pleins, l'**auto-compact** se déclenche : Claude Code RÉSUME
  l'historique pour faire de la place → il peut OUBLIER des contraintes ou
  RÉPÉTER du travail déjà fait
- C'est CE compteur qui dicte quand committer/pousser

| Compteur | Ce qu'il limite | Quand s'inquiéter |
|---|---|---|
| 5h / 7d | Volume de travail autorisé | Proche de 100% = pause forcée |
| Contexte (k/200k) | Qualité/cohérence de la session | > 70% = sécuriser le travail |

---

## 📊 Seuils d'action selon le CONTEXTE (% context used)

Repris et affiné après la session v4.1 (où on a frôlé l'auto-compact à 92%).

| Seuil contexte | Action OBLIGATOIRE |
|---|---|
| **< 50%** | Travail normal. On peut démarrer une grosse tâche. |
| **50%** | `git commit` checkpoint (wip). Tâche déjà en cours = on continue. |
| **70%** | `git push origin <branche>`. NE PAS démarrer de nouvelle grosse tâche. |
| **80%** | STOP nouvelles tâches. Finir/sécuriser uniquement. |
| **85-90%** | URGENCE : commit + push IMMÉDIAT. Aucun nouveau test/run. |
| **> 90%** | Commit/push depuis le TERMINAL BASH (pas Claude Code) pour ne pas consommer plus de contexte. Puis fermer. |

### Leçon vécue (31 mai)
À 85-92% de contexte, Claude Code continuait à lancer des tests de diagnostic
au lieu de committer, malgré les STOP. **Solution qui a marché :** taper la
commande git directement dans le TERMINAL BASH (fond violet), pas dans Claude
Code. Le bash exécute instantanément SANS consommer de contexte Claude Code.

```bash
# Commande de sauvetage à 90%+ (dans le terminal bash, pas Claude Code) :
cd ~/projet_zeta && git add -A && git commit -m "wip: checkpoint" && git push origin Riemann_Lab_C
```

---

## 🛑 Points d'arrêt obligatoires — la pratique qui sauve les runs

C'est la leçon la plus rentable de la session v4.1.

**Principe :** avant tout run long (plusieurs minutes), insérer dans le prompt
des POINTS D'ARRÊT où Claude Code DOIT montrer ses chiffres et attendre un
"OK continue" explicite. Formulation type :
```
- STOP ici. Montre-moi ces chiffres et attends mon "OK continue".
```

### Pourquoi ça vaut de l'or (preuve chiffrée)
Au point d'arrêt n°1 de v4.1, le test a révélé **359 désaccords** sur la
détection des changements de signe. Sans ce point d'arrêt, un run de plusieurs
heures aurait RATÉ des centaines de zéros sans alerte. Le test a tué le bug
en quelques minutes, avant le run long.

### Grille de décision à un point d'arrêt de détection
| Ce que tu vois | Décision |
|---|---|
| 0 désaccord + mêmes changements de signe partout | "OK continue" |
| Écart numérique ~1e-3 mais 0 désaccord | "OK continue" (normal, c'est la troncature RS) |
| Désaccords > 0, ou nb de changements de signe différent | STOP — diagnostiquer avant tout run |

---

## 🤖 Permissions d'édition — ne pas cliquer "allow all"

Quand Claude Code demande d'éditer un fichier :
```
Do you want to make this edit?
1. Yes
2. Yes, allow all edits during this session (shift+tab)
3. No
```
- Choisir **1 (Yes)** pour valider l'édition au cas par cas
- ÉVITER **2 (allow all)** en phase de débogage délicat : tu perds le contrôle
  et la visibilité sur chaque modification
- Les petits tests de diagnostic (ex: test parallélisme avec sleep) sont sûrs → Yes

---

## 📋 Coller un bloc de commandes généré par une IA

Les blocs de commandes fournis par Claude (ou autre) contiennent parfois des
**placeholders** à remplacer — typiquement `~/chemin/vers/fichier.md`. Collés tels
quels, ils provoquent une **chaîne de non-opérations silencieuse** :
```bash
cp ~/chemin/vers/Handoff.md .   # ÉCHOUE → git add ne trouve rien
                                # → commit "aucune modification" → push "up-to-date"
```
Aucune erreur bloquante, mais **rien n'a été poussé.** (Vécu le 1ᵉʳ juin.)

Réflexes :
1. **Lire le bloc avant de le coller** — repérer tout `chemin/vers`, `<branche>`, `FICHIER` à remplacer.
2. Mettre le **vrai chemin** (`~/Téléchargements/...`).
3. **Vérifier le résultat** : `head -3 fichier.md` après un `cp`, et toujours regarder
   la sortie de `git commit` / `git push` (« 1 file changed » = OK ; « up-to-date »
   après une modification attendue = quelque chose a échoué en amont).

> Détail des pièges Git associés (`git rm` vs `rm`, untracked ≠ page wiki) :
> voir `Guide-Git-GitHub.md` § 21.

---

## 🔐 Sécurité Git — secrets

**Règle d'or :** un secret (token, mot de passe, clé) ne va JAMAIS dans un
fichier suivi par Git.

- Mettre les fichiers de config sensibles (ex: `.mcp.json`) dans `.gitignore`
  AVANT le premier commit
- `.gitignore` ne purge PAS le passé : si un secret est déjà commité, il faut
  réécrire l'historique (`git filter-repo --path FICHIER --invert-paths`)
- Si GitHub Push Protection bloque (GH013) : **révoquer le token d'abord**,
  puis purger l'historique. NE JAMAIS cliquer "unblock-secret".
- Vérifier qu'un fichier est bien ignoré : `git check-ignore .mcp.json`

---

## 💾 Sauvegarder une session

### Fin de session propre
```bash
git add -A
git commit -m "wip: checkpoint [description]"
git push origin <branche>
```

### Si la session a produit des résultats à transmettre
Créer `docs/session_checkpoint_YYYYMMDD.md` avec : état actuel, résultats
validés, problème restant, prochaine étape. À reprendre au démarrage suivant.

### Mémo de reprise
Toujours laisser dans le Handoff un bloc "À recoller au prochain démarrage"
qui résume l'état exact → gain de 20 min au redémarrage.

---

## 🔀 Git — Règles du projet

| Branche | Usage |
|---|---|
| `Riemann_Lab_IA` | Développement principal, docs, wiki |
| `Riemann_Lab_C` | Phase C — Illinois C/libmpfr |
| `main` | Stable uniquement |

- Tous les `.md` → wiki (`~/projet_zeta/Riemann_Lab.wiki/`, branche `master`)
- `Handoff.md` ne va JAMAIS dans le repo principal `Riemann_Lab_IA`
- Convention commit : `feat(...)`, `fix(...)`, `docs(...)`, `chore: ...`, `wip: ...`

---

## 🧠 Choix du modèle (Sonnet vs Opus)

- **Sonnet 4.6** : code routinier, exécution, tests → consomme moins les fenêtres
- **Opus 4.8** : décisions d'architecture délicates, diagnostic complexe → plus cher
- Sur Pro : rester sur Sonnet par défaut, basculer (`/model`) sur Opus seulement
  pour les blocages d'architecture.

---

> Auteur : hprzeta · Mise à jour : 1ᵉʳ juin 2026 · 1 fichier MD modifié (Bonnes-Pratiques-Claude-Code.md)
