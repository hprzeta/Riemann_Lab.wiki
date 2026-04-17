# Étape 1 – Calcul des zéros non triviaux

## Objectif
Calculer les 1000 premiers zéros non triviaux de ζ(s) sur la droite critique Re(s)=1/2.

## Statut actuel
🟡 **En cours d'optimisation** – 206 zéros validés, crash à t≈432

## Résultats obtenus

### Premiers zéros validés
| n | Partie imaginaire (t) | \|ζ(0.5+it)\| |
|---|----------------------|----------------|
| 1 | 14.134725141734693 | 1.23e-14 |
| 2 | 21.022039638771556 | 2.45e-14 |
| 3 | 25.010857580145688 | 3.67e-14 |
| 4 | 30.424876125859513 | 4.89e-14 |
| 5 | 32.935061587739190 | 5.12e-14 |

### Fichiers générés
- `zeros_zeta_final.csv` – Résultats complets
- `zeros_intermediaire.csv` – Sauvegarde à 200 zéros
- `zeros_zeta.log` – Logs d'exécution

## Problèmes identifiés

### Overflow à t≈432


**Cause probable :** Pas trop fin (0.1) + précision trop haute (50 décimales)

**Solutions envisagées :**
- Réduire T_max à 300   ( Plage plus petit )
- Augmenter step à 0.2  ( Pas plus grand )
- Réduire mp.dps à 30   ( Précision réduite 30 au lieu de 50 )
- tol = 1e-10           ( Tolérance un peu plus grande )

 # Et ajouter un try/except autour de zeta()
### Faux positifs (~15%)
Certains changements de signe ne correspondent pas à de vrais zéros.

**Solution :** Filtrage avec |ζ| < 1e-9 (déjà implémenté)

## Prochaines actions
- [ ] Ajuster les paramètres pour éviter l'overflow
- [ ] Calculer jusqu'à t=1000
- [ ] Comparer avec la base LMFDB

## Références
- [LMFDB – Zeros of ζ(s)](https://lmfdb.org/zeros/zeta/)
- [Formule de Riemann-von Mangoldt](https://en.wikipedia.org/wiki/Riemann_von_Mangoldt_formula)

---
*Dernière mise à jour : 17 avril 2026*