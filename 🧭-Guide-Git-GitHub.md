# 🧭 Guide Git & GitHub — projet_zeta

> Principe fondamental : **tout se fait en LOCAL, puis on pousse vers GitHub.**
> Ne jamais modifier directement sur GitHub (sauf urgence).

---

## 🎨 Tableau d'icônes pour tes titres

| Icône | Idée d'usage |
|-------|-------------|
| 🧭 | Navigation, guide, workflow |
| 🔬 | Tests, résultats, analyse |
| 📐 | Théorie, mathématiques |
| 📊 | Graphiques, données, stats |
| 🧮 | Calculs, scripts |
| 📝 | Notes, documentation |
| 🗂️ | Organisation, structure |
| 🚀 | Lancement, déploiement |
| 🔧 | Configuration, maintenance |
| 🐛 | Bug, correction |
| ✅ | Validation, succès |
| ⚠️ | Avertissement |
| 📦 | Dépendances, packages |
| 🌿 | Branche Git |
| 🏷️ | Tag, version |
| 📌 | Point important |
| 🔗 | Lien, référence |
| 💡 | Idée, astuce |
| 🗒️ | Wiki, page |
| 🐙 | GitHub |

---

## 📋 Workflow de travail

```
Fichiers locaux  →  git add  →  git commit  →  git push  →  GitHub
git pull   →   tu travailles   →   git add   →   git commit   →   git push
```

---

## 1. 🚀 Créer un nouveau dépôt

### Sur GitHub d'abord
1. Aller sur [github.com](https://github.com) → **New repository**
2. Nommer le dépôt (ex: `projet_zeta`)
3. Cocher **Add a README**
4. Cliquer **Create repository**

### Puis cloner en local
```bash
cd ~/
git clone https://github.com/hprzeta/projet_zeta.git
cd projet_zeta
```

---

## 2. 📥 Cloner un dépôt existant

```bash
# Dépôt principal
git clone https://github.com/hprzeta/projet_zeta.git

# Wiki du dépôt
git clone https://github.com/hprzeta/projet_zeta.wiki.git
```

---

## 3. 📤 Pousser des fichiers

### Un dossier du projet (dépôt général)
```bash
cd ~/projet_zeta
git add src/tests/
git commit -m "docs: ajout interprétation test T40 — zéros ζ(s)"
git push
```

### Un fichier spécifique
```bash
cd ~/projet_zeta
git add src/tests/interpreation_test/T40zero/compute_zeros_zeta.py
git commit -m "feat: script calcul zéros ζ(s) T40"
git push
```

### Tout ce qui a changé
```bash
cd ~/projet_zeta
git add .
git commit -m "chore: mise à jour générale"
git push
```

### Page Wiki
```bash
cd ~/projet_zeta/Riemann_Lab.wiki
git add "🔬-Interprétation-des-résultats-de-tests.md"
git commit -m "docs: ajout interprétation des résultats de tests T40 ζ(s)"
git push origin master
```

---

## 4. 🔍 Contrôler l'état du dépôt

```bash
# Voir ce qui a changé / ce qui est prêt à committer
git status

# Voir l'historique des commits
git log --oneline

# Voir les différences avant d'ajouter
git diff

# Voir les branches existantes
git branch -a
```

---

## 5. 🌿 Travailler avec les branches

```bash
# Créer une nouvelle branche et basculer dessus
git checkout -b T500-zeros

# Voir sur quelle branche on est
git branch

# Basculer sur une branche existante
git checkout master

# Pousser une nouvelle branche vers GitHub
git push origin T500-zeros

# Fusionner une branche dans master (depuis master)
git checkout master
git merge T500-zeros

# Supprimer une branche locale après fusion
git branch -d T500-zeros
```

> 💡 **Bonne pratique :** une branche par expérience (ex: `T500-zeros`, `T1000-gue`, `refactor-illinois`)

---

## 6. ✏️ Renommer un fichier

```bash
cd ~/projet_zeta
git mv ancien_nom.py nouveau_nom.py
git commit -m "refactor: renommage ancien_nom → nouveau_nom"
git push
```

> ⚠️ Toujours utiliser `git mv` plutôt que `mv` seul — Git garde ainsi l'historique du fichier.

---

## 7. 🔙 Retrouver / Annuler

```bash
# Annuler les modifications d'un fichier non encore commité
git checkout -- nom_du_fichier.py

# Annuler le dernier commit (en gardant les fichiers)
git reset --soft HEAD~1

# Voir un ancien commit
git show abc1234

# Revenir à une version antérieure d'un fichier
git checkout abc1234 -- nom_du_fichier.py
```

---

## 8. 🏷️ Créer une version (tag)

```bash
# Créer un tag pour marquer une étape importante
git tag v0.1.0 -m "Première version — zéros T40 validés"

# Pousser le tag vers GitHub
git push origin v0.1.0
```

> 💡 **Suggestion pour projet_zeta :** tagger chaque palier validé (`v0.1-T40`, `v0.2-T500`, etc.)

---

## 9. 🗒️ Créer une nouvelle page Wiki

```bash
cd ~/projet_zeta/Riemann_Lab.wiki

# Créer le fichier en local
touch "📐-Partie-2-Méthode-Illinois.md"
# … éditer le fichier …

git add "📐-Partie-2-Méthode-Illinois.md"
git commit -m "docs: ajout page méthode Illinois"
git push origin master
```

---

## 10. 🐛 Créer un Issue (ticket)

Les Issues se créent directement sur GitHub :

1. Aller sur `github.com/hprzeta/projet_zeta` → onglet **Issues**
2. Cliquer **New issue**
3. Titre : ex. `Zéro manqué quand STEP=0.1 et T_MAX=100`
4. Description : reproduire le problème, coller le log
5. Assigner un label : `bug`, `enhancement`, `documentation`...

> 💡 Dans un commit, écrire `fix #12` fermera automatiquement l'issue n°12.

---

## 11. 🔄 Mettre à jour le dépôt local (récupérer les changements GitHub)

```bash
cd ~/projet_zeta
git pull

# Pour le wiki
cd ~/projet_zeta/Riemann_Lab.wiki
git pull origin master
```

---

## 12. 📦 Tags de commit (Conventional Commits)

| Tag | Signification | Exemple |
|-----|--------------|---------|
| `feat` | Nouvelle fonctionnalité | `feat: calcul zéros jusqu'à T500` |
| `fix` | Correction de bug | `fix: zéro manqué STEP trop grand` |
| `docs` | Documentation | `docs: ajout interprétation T40 ζ(s)` |
| `refactor` | Réécriture sans changer le comportement | `refactor: simplification Illinois` |
| `test` | Ajout/modification de tests | `test: vérification T40 vs LMFDB` |
| `chore` | Maintenance, config | `chore: mise à jour mpmath` |
| `style` | Mise en forme uniquement | `style: reformatage compute_zeros.py` |
| `perf` | Amélioration des performances | `perf: réduction temps de balayage` |
| `revert` | Annulation d'un commit | `revert: annulation refactor Illinois` |

---

## 13. 🆘 Commandes de secours

```bash
# Voir ce que Git sait de mes dépôts distants
git remote -v

# Réparer un push refusé (si GitHub est en avance sur local)
git pull --rebase
git push

# Vider le cache Git (si un fichier ignoré persiste)
git rm -r --cached .
git add .
git commit -m "chore: nettoyage cache Git"
```

---

## 14. 🎯 Flux de travail concret pour tester

```bash
# 1. Basculer sur la branche de test
git checkout Riemann_Lab_Test

# 2. Récupérer le code actuel de Riemann_Lab_IA
git merge Riemann_Lab_IA

# 3. Tu testes, tu modifies, tu casses...
python zeta_test.py

# 4. Si ça marche → tu ramènes dans Riemann_Lab_IA
git checkout Riemann_Lab_IA
git merge Riemann_Lab_Test

# 5. Si ça ne marche pas → aucun problème
# Riemann_Lab_IA est intact, tu recommences
```
---

*Guide personnel — hprzeta / projet_zeta — mis à jour le 21 avril 2026*
