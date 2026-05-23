# ~/.claude/CLAUDE.md — Instructions globales
> Fichier GLOBAL Claude Code — s'applique à tous les projets
> Mis à jour : 23 mai 2026

---

## Langue et style

- Toujours répondre en **français**
- Code commenté **ligne par ligne** en français
- Distinguer clairement : théorème prouvé / conjecture / heuristique / intuition
- Donner la réponse directe d'abord, puis les détails
- Formules en **LaTeX**

## Règles générales de code

- Commentaires en français
- `plt.savefig()` + `plt.close()` — jamais `plt.show()` en production
- Ne pas utiliser `joblib` avec `mpmath` (GMP non thread-safe)

## Projet principal actif

```
Riemann_Lab — ~/projet_zeta/
Voir ~/projet_zeta/CLAUDE.md  ou CLAUDE_projet_zeta pour le contexte complet
```

---
*Dernière mise à jour : 23 mai 2026 — 26 lignes*
