# Riemann_Lab — Handoff
> Dernière mise à jour : **31 mai 2026 — 02h00** · hprzeta
> Branche active : `Riemann_Lab_C` · Dernier commit : `368d090`

> 🧭 **Ce fichier est volontairement court.** Il ne contient que *l'état courant* et la
> *prochaine action*. Il est **remplacé** (pas enrichi) à chaque fin de session.
> - L'historique complet daté → `JOURNAL.md`
> - La stack outils / roadmap / formation → `STACK.md`

---

## 🚀 REPRENDRE ICI

### Prochaine action

**État :** ménage skills terminé — `zeta-lab` obsolète retiré des 4 branches,
`.mcp.json` protégé partout, token jamais exposé.

**Deux chantiers en attente (au choix de l'ordre) :**

1. **Versionner les bons skills** — Phase 2 du plan `docs/plan_versionner_skills_20260601.md` :
   sur `Riemann_Lab_IA`, déplacer les 4 skills de `~/.claude/skills/` vers `.claude/skills/`,
   commit + push, puis Phase 3 (merge IA→C). (Les bons skills sont intacts dans le perso.)

2. **Valider v4.1** — fix findroot déjà commité (`7f5bd02`). Lancer la Vérif A (T=300)
   puis Vérif B (précision grand t) du prompt `src/ia/prompts/prompt_v4_1_findroot_20260531.md`.


### Commandes d'ouverture

```bash
cd ~/projet_zeta/
source zeta_env/bin/activate
git checkout Riemann_Lab_C
git pull origin Riemann_Lab_C
claude
```

---

## ✅ Ce qui fonctionne (état actuel)

| Fichier | Rôle | Statut |
|---|---|---|
| `compute_zeros_v2.py` | Z(t) + Illinois + mpmath 50 dps | ✅ 10 142 zéros |
| `compute_zeros_v3.py` | Orchestrateur parallèle + Turing | ✅ opérationnel |
| `compute_zeros_v5.py` | Illinois_C pur 100 %, biais < 1e-13 | ✅ validé (lent) |
| `compute_zeros_v4_1.py` | Détection `Z_vect_correct` + 4 workers | ⚠️ juste mais lent (1.1 z/s) |
| `riemann_siegel.py` | Formule RS | ✅ |
| `theta_rapide.py` | θ(t) via Stirling | ✅ |
| `turing_validation.py` | N(T) Turing-Backlund | ✅ |

---

## ⚠️ Formules critiques — ne jamais reproduire les erreurs

**N(T) — le `e` est obligatoire :**
$$N(T) = \frac{T}{2\pi} \ln\!\left(\frac{T}{2\pi e}\right)$$
Sans le `e` : N(100 000) sous-estimé de ~64 % (49 346 au lieu de 138 067).

**STEP sécurisé (évite les zéros manqués) :**
$$\text{STEP} = \min\!\left(\frac{2\pi}{5 \ln(T_{\max}/2\pi)},\ 0.10\right)$$

**Riemann-Siegel** ($N = \lfloor\sqrt{t/2\pi}\rfloor$, propre à **chaque** $t$) :
$$Z(t) = 2\sum_{n=1}^{N} \frac{\cos(\theta(t) - t \ln n)}{\sqrt{n}} + R(t)$$

**θ(t) asymptotique (Stirling) :**
$$\theta(t) = \frac{t}{2}\ln\frac{t}{2\pi} - \frac{t}{2} - \frac{\pi}{8} + \frac{1}{48t} + \frac{7}{5760\,t^3} + O(t^{-5})$$

---

## 📐 Règles KaTeX (critique)

| ❌ Interdit | ✅ Correct |
|---|---|
| `\operatorname{Re}` | `\text{Re}` |
| `\operatorname{Im}` | `\text{Im}` |

Délimiteurs : `$...$` inline · `$$...$$` display.

---

## 🔐 Rappel sécurité Git

```bash
git status              # TOUJOURS avant git add -A
grep mcp .gitignore     # .mcp.json ne doit JAMAIS être commité
```
Un secret exposé = secret mort : **on le révoque toujours**, on ne suit jamais le lien
« unblock-secret » de GitHub.

---

## 🔗 Références rapides

| Ressource | Lien |
|---|---|
| Site du projet | https://hprzeta.github.io/Riemann_Lab/ |
| LMFDB | https://lmfdb.org/zeros/zeta/ |
| Journal complet | `JOURNAL.md` |
| Stack & roadmap | `STACK.md` |

---

## 🔻 Avant de fermer la session

1. Ajouter un **pavé daté en haut de `JOURNAL.md`** (résumé de la session).
2. **Écraser** la section « REPRENDRE ICI » ci-dessus avec le nouvel état.
3. Ne pas toucher au reste de ce fichier ni à `STACK.md` (sauf nouvel outil).

---
> *Mise à jour : 31 mai 2026 — 02h00 · Handoff.md (1 fichier MD modifié) · ~135 lignes*
