> **Fichier :** Prompts-Claude-Code.md · **Dossier :** wiki racine
> **Branche :** master · **Auteur :** hprzeta · **MAJ :** 2026-06-03

# 📚 Prompts Claude Code — Riemann_Lab

> Page index des prompts utilisés depuis le début du projet.
> Source complète (prompts + résultats + leçons) :
> [`scripts/ia_prompts/ia_prompts_riemann_lab_complet.md`](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/scripts/ia_prompts/ia_prompts_riemann_lab_complet.md)

---

## Sessions et prompts

| # | Date | Prompt | Résultat clé |
|---|---|---|---|
| S01 | 9 mai 2026 | Démarrage projet zêta | Contexte initial, pile Ubuntu |
| S02 | 17 mai 2026 | v2 → v3 (10 problèmes) | compute_zeros_v3.py · ×7.6 vs v2 |
| S03 | 19 mai 2026 | Handoff + Second Cerveau IA | Architecture RAG définie |
| S04 | 21 mai 2026 | Enrichissement Formules_zeta | 10 142 zéros · Phase 0 validée |
| S05 | 22 mai 2026 | Réparation liens MD | Footer avec nb lignes |
| S06 | 23 mai 2026 | KaTeX + audit Formules_zeta | Bugs `%` documentés · 563 lignes |
| S07 | 23 mai 2026 | SKILL.md + CLAUDE.md cascade | 4 CLAUDE.md + 2 skills |
| S08 | 24 mai 2026 | **Phase C Illinois C/libmpfr** | `illinois_mpfr.so` compilé |
| S09 | 24 mai 2026 | Connexion MCP GitHub | 26 tools connectés |
| S10 | 25 mai 2026 | Fix liens wiki 404 | Fichiers à la racine wiki |
| S11 | 30 mai 2026 | Point d'état + priorité | Prompt reprise session |
| S12 | 30 mai 2026 | Validation Phase C Voie B v5 | Illinois C pur 100% · biais <1e-13 |
| S13 | 31 mai 2026 | Versionner les skills | 4 skills dans `.claude/skills/` |
| S14 | 3 juin 2026 | Maintenance dépôts (4 prompts) | gitignore · inbox-ia · CLAUDE.md sync |
| **S15** | **3 juin 2026** | **Option B — Fix Illinois** | **18.65 z/s · T=10000 en 9.1 min · ×18 ✅** |
| S16 | 13 juin 2026 | Documentation complète v12 | 2 rapports créés · 9 pages wiki mises à jour · site mis à jour · 0 manquant |

---

## 10 leçons clés sur les prompts

1. **Structure obligatoire** : Tâche 1, 2, 3... — Claude suit l'ordre
2. **Critères chiffrés** : `< 1e-12`, `> 15 z/s`, `19/20`
3. **Une tâche = un commit**
4. **Mentionner la branche** dès la première ligne
5. **`/clear` entre prompts** — économise les tokens
6. **Taille idéale** : 20–50 lignes
7. **`git check-ignore -v .mcp.json`** avant tout push
8. **`cp` avant `mv`** — commit = filet de sécurité
9. **`/clear` dès que `uncached > 50k`** ou cache COLD
10. **Points d'arrêt** : `STOP ici. Montre les chiffres et attends mon OK`

---

## Voir aussi

- [[Bonnes-Pratiques-Claude-Code]] — règles tokens, modèles, permissions
- [[Guide-Git-GitHub]] — workflow git détaillé
- [[STACK]] — outils, roadmap, formation

---

---

## Session 2026-06-13 — Documentation complète v12

### Contexte
Run v12 terminé : ~138 080 zéros · 0 manquant · 8.8 min · ×16.9 vs v10 · Turing COMPLET ✅

### Résultat
15 tâches exécutées : 2 rapports d'analyse créés (`analyse_problemes_v9_v10.md`, `analyse_problemes_v10_v12.md`),
9 pages wiki mises à jour (Home, Etape-1, STACK, Bibliotheques, Formules_zeta, JOURNAL, Plancher-Hardware-Architecture, Prompts-Claude-Code),
site `docs/index.html` mis à jour (v12 en surbrillance dorée), Handoff réécrit.

---

*Prompts-Claude-Code.md · wiki racine · master · hprzeta · MAJ 2026-06-13 · ~72 lignes*
