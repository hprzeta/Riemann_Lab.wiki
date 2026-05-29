# Commandes — Archivage + Push Wiki
> 29 mai 2026 — Riemann_Lab

---

## Étape 1 — Lancer le script d'archivage v2

```bash
cd ~/projet_zeta/
cp ~/Téléchargements/archiver_fichiers_obsoletes_v2.sh .
chmod +x archiver_fichiers_obsoletes_v2.sh
./archiver_fichiers_obsoletes_v2.sh
```

---

## Étape 2 — Vérifier ce qui a été archivé

```bash
ls -la ~/projet_zeta/docs/archive/
ls -la ~/projet_zeta/docs/archive/python_obsoletes/
ls -la ~/projet_zeta/docs/archive/csv_anciens/
ls -la ~/projet_zeta/docs/archive/scripts_shell/
```

---

## Étape 3 — Copier les fichiers dans le wiki

```bash
cd ~/projet_zeta/Riemann_Lab.wiki/
cp ~/Téléchargements/archive_fichiers_supprimes.md Archive-Fichiers-Obsoletes.md
cp ~/Téléchargements/Handoff.md Handoff.md
git add Archive-Fichiers-Obsoletes.md Handoff.md
git commit -m "docs: archive fichiers obsoletes + Handoff 29 mai 2026"
git push origin master
```

---

## Étape 4 — Committer l'archivage sur Linux dans Git

```bash
cd ~/projet_zeta/
git add docs/archive/
git commit -m "chore: archive fichiers obsoletes — libere espace projet Claude"
git push origin Riemann_Lab_IA
```

---

## Étape 5 — Uploader dans le projet Claude

```
claude.ai → Projet "Hypothèse de Riemann" → "+"
→ Uploader dans cet ordre :
  1. Handoff.md          (29 mai — 788L)
  2. CLAUDE.md           (29 mai — 285L)
  3. archive_fichiers_supprimes.md
  4. Les 9 PDF depuis ~/projet_zeta/pdf/optimisation/Voie_b_5/
```

---

## Étape 2 — Vérifier ce qui a été archivé

```bash
ls -la ~/projet_zeta/docs/archive/
ls -la ~/projet_zeta/docs/archive/python_obsoletes/
ls -la ~/projet_zeta/docs/archive/csv_anciens/
ls -la ~/projet_zeta/docs/archive/scripts_shell/
```

---

## Étape 3 — Copier le fichier archive dans le wiki

```bash
cd ~/projet_zeta/Riemann_Lab.wiki/
cp ~/Téléchargements/archive_fichiers_supprimes.md Archive-Fichiers-Obsoletes.md
git add Archive-Fichiers-Obsoletes.md
git commit -m "docs: add archive fichiers obsoletes 29 mai 2026"
git push origin master
```

---

## Étape 4 — Committer l'archivage dans Git (optionnel)

```bash
cd ~/projet_zeta/
git add docs/archive/
git commit -m "chore: archive fichiers obsoletes — libere espace projet Claude"
git push origin Riemann_Lab_IA
```

---

## Étape 5 — Uploader les 9 PDF dans Claude

Une fois de la place libérée dans le projet Claude :

```
claude.ai → Projet "Hypothèse de Riemann"
→ Project knowledge → Ajouter des fichiers
→ Uploader depuis ~/projet_zeta/pdf/optimisation/Voie_b_5/
```

Ordre recommandé :
1. `Handoff.md` mis à jour
2. `CLAUDE.md` mis à jour
3. `archive_fichiers_supprimes.md`
4. Les 9 PDF
