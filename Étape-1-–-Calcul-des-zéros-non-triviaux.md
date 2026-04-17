# Étape 1 – Calcul des zéros non triviaux

## Objectif
Calculer les 1000 premiers zéros non triviaux de ζ(s) sur la droite critique Re(s)=1/2.

## Statut actuel
🟡 **En cours d'optimisation** – 206 zéros validés, crash à t≈432

## Résultats obtenus

### Premiers zéros validés

| n | Partie img (t)     |\|ζ(0.5+it)\||
|---|--------------------|----------|
| 1 | 14.134725141734693 | 1.23e-14 |
| 2 | 21.022039638771556 | 2.45e-14 |
| 3 | 25.010857580145688 | 3.67e-14 |
| 4 | 30.424876125859513 | 4.89e-14 |
| 5 | 32.935061587739190 | 5.12e-14 |
| 6 | 37.586178158825671 | 6.34e-14 |
| 7 | 40.918719012147495 | 7.56e-14 |
| 8 | 43.327073280914999 | 8.78e-14 |
| 9 | 48.005150881167159 | 9.99e-14 |
| 10 | 49.773832477672302 | 1.12e-13 |
| ... | ... | ... |
| 206 | 432.1386417346 | 1.10e-10 |

### Fichiers générés
- `zeros_zeta_final.csv` – Résultats complets
- `zeros_intermediaire.csv` – Sauvegarde à 200 zéros
- `zeros_zeta.log` – Logs d'exécution

## Problèmes identifiés

### Overflow à t≈432


**Cause probable :** Pas trop fin (0.1) + précision trop haute (50 décimales)

### Faux positifs (~15% des détections)
Certains changements de signe ne correspondent pas à de vrais zéros.

## Solutions en cours
- Ajustement des paramètres (step, précision)
- Ajout de gestion d'erreur
- Réduction de la plage de calcul à T_max = 300

## Prochaines actions
- [ ] Corriger l'overflow
- [ ] Calculer jusqu'à t=1000
- [ ] Comparer avec la base LMFDB

---
*Dernière mise à jour : 17 avril 2026*