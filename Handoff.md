# Riemann_Lab — Handoff
> Dernière mise à jour : **1ᵉʳ juin 2026** · hprzeta
> Branche active : `Riemann_Lab_C` · Dernier commit : `d9bb267`

> 🧭 **Ce fichier est volontairement court.** Il ne contient que *l'état courant* et la
> *prochaine action*. Il est **remplacé** (pas enrichi) à chaque fin de session.
> - L'historique complet daté → `JOURNAL.md`
> - La stack outils / roadmap / formation → `STACK.md`

---

## 🚀 REPRENDRE ICI

### Prochaine action

**État :** v4.1 « illinois_mpfr post-fork » implémentée et committée (`d9bb267`).
Le `.so` Illinois_C est chargé **après le fork** des workers → chaque process a son
propre handle → vrai parallélisme ×4 retrouvé, **tout en gardant Illinois_C** (au lieu
du fallback `mpmath.findroot` de `7f5bd02`). Fallback mpmath conservé pour `t < 300`.
**Mesuré : 41 z/s (×39).** ⚠️ Tests **unitaires** OK — run de validation complet PAS encore fait.

**Prochaine action — valider v4.1 avant tout run long :**

1. **Vérif A (T=300)** puis **Vérif B (précision grand t)** —
   prompt `src/ia/prompts/prompt_v4_1_findroot_20260531.md`.
   Critères : Turing COMPLET · LMFDB 19/20 < 1e-10 · Illinois_C pur ~100 %.
2. Si A+B ✅ → run **T=1000**, puis **T=10 000** (Turing-Backlund complet).
3. Puis rapport `v5 → v4.1` : `pdf/optimisation/analyse_problemes_v5_v4_1.pdf`.

**En attente (non bloquant) :** versionner les bons skills — Phase 2 du plan
`docs/plan_versionner_skills_20260601.md` (déplacer les 4 skills de `~/.claude/skills/`
vers `.claude/skills/` sur `Riemann_Lab_IA`, puis Phase 3 merge IA→C).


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
| `compute_zeros_v4_1.py` | Détection `Z_vect_correct` + Illinois_C post-fork + 4 workers | ✅ 41 z/s (×39) · tests unitaires OK · validation complète à confirmer |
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
> *Mise à jour : 1ᵉʳ juin 2026 · Handoff.md (1 fichier MD modifié) · ~140 lignes*
