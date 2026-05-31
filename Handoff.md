# Riemann_Lab — Handoff
> Dernière mise à jour : **31 mai 2026 — 02h00** · hprzeta
> Branche active : `Riemann_Lab_C` · Dernier commit : `368d090`

> 🧭 **Ce fichier est volontairement court.** Il ne contient que *l'état courant* et la
> *prochaine action*. Il est **remplacé** (pas enrichi) à chaque fin de session.
> - L'historique complet daté → `JOURNAL.md`
> - La stack outils / roadmap / formation → `STACK.md`

---

## 🚀 REPRENDRE ICI

**État au 31 mai 2026 — 02h00 :**
- v4.1 créée et **validée sur la justesse** (commit `368d090` sur `Riemann_Lab_C`).
- `Z_vect_correct` : détection vectorisée corrigée, **0 désaccord** vs `mpmath.siegelz`.
- Run T=300 : 138/138 zéros, Turing **COMPLET**, LMFDB 19/20 ✅.
- **MAIS vitesse = 1.1 z/s** (cible 15–20). La détection n'est **plus** le goulot.
- Goulot restant : **l'affinage Illinois** (callback ctypes lent + parallélisme cassé ×1.84).

### Prochaine action

Fix findroot commité (non validé). Reprendre à la Vérif A (T=300)
du prompt `prompt_v4_1_findroot_20260531.md`, puis Vérif B (précision grand t).

**Séquence :**
1. ⛔ Vérif A — run T=300 : 138/138, Turing COMPLET, LMFDB 19/20, vitesse > 1.1 z/s. Stop, montre les chiffres.
2. ⛔ Vérif B — précision grands t (~9900) : valider DPS_AFFINAGE=15 ou remonter à 20/25.
3. Run T=1000 de confirmation (après feu vert sur A et B).
4. Rapport de transition `v5 → v4.1` (auteur hprzeta, date, formules LaTeX).
5. MAJ `CLAUDE.md` (état projet) + pavé daté dans `JOURNAL.md`.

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
