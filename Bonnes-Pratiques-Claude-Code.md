# Bonnes pratiques — Claude & Claude Code
> Guide vivant — enrichi au fur et à mesure des sessions  
> Projet : Riemann_Lab / hprzeta  
> Dernière mise à jour : 30 mai 2026

---

## 🖥️ Claude Code — Gestion des tokens et du contexte

### Surveiller la barre de contexte
La barre en bas de Claude Code affiche :
```
5h | 30% | 3h31m restantes | cache COLD
```

| Seuil | Action |
|---|---|
| < 50% | ✅ Continuer normalement |
| 50% | ⚠️ Faire un `git commit` de ce qui est fait |
| 70% | 🔴 Dire à Claude Code de tout committer et s'arrêter |
| 80%+ | 🔴 Taper `/clear` pour repartir propre |

### Auto-compact — comprendre et éviter

**Auto-compact** = quand Claude Code atteint la limite de contexte, il résume
automatiquement toute la conversation pour libérer de la place.
Ce résumé est imparfait → il peut oublier des contraintes ou répéter du travail.

```
200 000 tokens disponibles par session
  42% utilisés  = ~84 000 tokens consommés
  11% restants  → auto-compact imminent ⚠️
```

**Quand fermer proprement :**
- Le travail est commité et poussé sur GitHub
- Il ne reste rien à faire dans la session
- La prochaine mission doit démarrer propre à 0%

**Comment fermer :**
```bash
exit   # dans le terminal VSCode
```
Ou Ctrl+C dans la fenêtre Claude Code → fermer l'onglet.

**Règle :** ne jamais laisser Claude Code dépasser 80% si du travail important reste à faire.
Une nouvelle session repart à 0% — toujours plus efficace qu'une session compressée.


- Lui donner **une mission claire à la fois**
- Si la mission est longue → lui demander de **committer étape par étape**
- Éviter les boucles infinies de tests qui consomment des tokens inutilement

---

## 📊 Suivre sa consommation de tokens — ccusage

### Comprendre les deux limites de l'abonnement (≠ « 5h par jour »)

L'abonnement Claude a **DEUX compteurs superposés**, partagés entre Claude Code,
le chat Claude.ai et Cowork (brûler dans l'un = perdre dans les autres) :

| Compteur | Fonctionnement | Reset |
|---|---|---|
| **Fenêtre 5h** (glissante) | Démarre au 1er message, dure 5h | Auto, 5h après le 1er message |
| **Plafond hebdomadaire** | Budget d'heures de calcul / semaine | Tous les 7 jours |

⚠️ Ce n'est **pas** « 5h par jour » : on peut enchaîner plusieurs fenêtres de 5h
dans une journée. Mais le **plafond hebdo** peut bloquer jusqu'au lundi suivant
si l'usage est intense. C'est souvent lui qui force à racheter de l'usage.

### Voir le RESTANT (la seule source fiable)

`ccusage` ne montre que le **passé consommé**, JAMAIS le restant.
Pour le quota restant à l'instant T :
- **claude.ai → Settings → Usage** → barres session 5h + hebdo + date de reset
- Dans Claude Code : commande `/status`
- Renouvellement / extra acheté : **Settings → Billing**

### ccusage — installer et lire (suivi du passé)

```bash
# Usage occasionnel — RIEN à installer (npx télécharge à la volée)
npx ccusage@latest            # résumé par jour
npx ccusage@latest blocks     # par blocs de session (fenêtres 5h)
npx ccusage@latest monthly    # par mois

# Élargir la fenêtre du terminal AVANT de lancer
# sinon "Compact Mode" cache les colonnes Cache Create / Cache Read / Total
```

**Colonnes du tableau ccusage :**

| Colonne | Signification |
|---|---|
| Input | Texte neuf que TU tapes (toujours petit) |
| Output | Ce que Claude génère |
| Cache Create | 1ère mise en cache d'un contenu |
| **Cache Read** | **Contexte relu à chaque tour** (CLAUDE.md, fichiers, historique) — domine tout |
| Total Tokens | Somme des 4 |
| Cost (USD) | Coût équivalent au tarif API (≠ ce qui est décompté de l'abo) |

> 💡 La colonne **Cache Read** explique pourquoi un Input minuscule peut coûter cher :
> tout le contexte est relu à chaque message. D'où l'intérêt de `/clear` et des `.md` légers.

### ⚠️ Piège npm : JAMAIS `npm install -g` avec sudo

```bash
sudo npm install -g ccusage   # ❌ fichiers en root → EPERM chmod au lancement
```

**Solution propre (une fois pour toutes) — prefix dans le HOME :**
```bash
sudo npm uninstall -g ccusage          # nettoyer la version root cassée
mkdir -p ~/.npm-global
npm config set prefix ~/.npm-global
echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
npm install -g ccusage                 # SANS sudo → OK
```
→ Tous les futurs `npm install -g` (n8n, flowise…) iront dans `~/.npm-global`,
plus jamais de EACCES/EPERM ni de sudo.

---

## 💰 Économiser les tokens — réflexes prioritaires

Par ordre d'impact (du plus rentable au moins) :

1. **PDF → `.md` AVANT de charger.** Un PDF est lourd à traiter ET reste en
   Cache Read (relu à chaque tour). Un `.md` pèse 10–50× moins en tokens.
   > Leçon 29 mai : 9 PDF chargés ont vidé la fenêtre 5h très vite.
2. **`/clear`** entre deux tâches sans rapport → vide le contexte accumulé.
3. **Donner des extraits ciblés**, pas le document entier (politique RAG max 3 chunks).
4. **Fermer les gros fichiers** dans l'éditeur quand Claude Code n'en a pas besoin.
5. **Une mission claire à la fois**, committer étape par étape.

### Script — convertir tout un dossier de PDF en `.md` (marker)

`scripts/pdf_to_md.sh` : convertit chaque `fichier.pdf` d'un dossier en
`fichier.md` (même nom, même dossier) via `marker_single`. Le dossier est
passé en argument dynamique. Saute les `.md` déjà créés, gère les noms avec
espaces, affiche un bilan.

```bash
# Activer le venv (marker y est installé)
source ~/projet_zeta/zeta_env/bin/activate

# Convertir un dossier de PDF
~/projet_zeta/scripts/pdf_to_md.sh ~/projet_zeta/pdf/optimisation/Voie_b_5
```

**Sortie :** `Voie_b_5/rapport.pdf` → `Voie_b_5/rapport.md` (texte + formules LaTeX).

**Notes :**
- 1ʳᵉ exécution = téléchargement des modèles marker (~quelques centaines de Mo) ;
  utilise le GPU GTX 960M si CUDA dispo.
- Ne **pas** commiter les `.md` générés (fichiers de travail) → seul le script va sur Git.
  Optionnel : ajouter `pdf/**/*.md` au `.gitignore`.
- Erreur *unrecognized arguments: --output_dir* → vieille version : `pip install -U marker-pdf`.
- Le script est du **code** → repo principal, branche `Riemann_Lab_IA` (pas le wiki).

---

## 📋 Prompts — Bonnes pratiques

### Structure d'un bon prompt Claude Code
```
1. Lis [fichier de contexte]
2. Travaille sur [branche Git précise]
3. Ne casse pas [fichier validé]
4. Mission : [action précise]
5. Contrainte : [limite stricte]
6. Critères de succès : [mesurables]
```

### Toujours préciser les contraintes négatives
- "Ne pas lancer T=10000 avant validation T=650"
- "Ne pas modifier compute_zeros_v4.py"
- "Ne pas assouplir le seuil 1e-8"

### Demander le plan avant le code
Pour les tâches complexes, commencer par :
```
Donne-moi ton plan détaillé étape par étape
avant de commencer à coder.
```
→ Valider le plan avant de dire "Go"

---

## 💾 Sauvegarder la session

### Récupérer le terminal après une session
Le terminal de Claude Code s'efface à la fermeture. Pour garder une trace :
- Clic droit dans le terminal → "Save Terminal Output"
- Ou demander à Claude Code en fin de session :
```
Génère un rapport markdown de synthèse docs/session_YYYYMMDD.md
avec tous les fichiers créés, résultats de tests et commandes git.
```

### Augmenter le scrollback terminal VSCode
```
Paramètres VSCode → terminal.integrated.scrollback → 10000
```

---

## 🔀 Git — Règles du projet

### Branches
| Branche | Usage |
|---|---|
| `Riemann_Lab_IA` | Développement principal, docs, wiki |
| `Riemann_Lab_C` | Phase C — Illinois C/libmpfr |
| `main` | Stable uniquement |

### Fichiers MD → toujours dans le wiki
```bash
# Tous les .md vont dans le wiki (repo séparé)
cd ~/projet_zeta/Riemann_Lab.wiki/
cp fichier.md .
git add fichier.md
git commit -m "docs: ..."
git push origin master
```
⚠️ **Handoff.md ne va JAMAIS dans le repo principal**

### Convention de commit
```
feat(phase-c): nouvelle fonctionnalité
fix(z_function): correction bug
docs(handoff): mise à jour état
chore: nettoyage, revert
```

---

## 🤖 Multi-LLM — Bonnes pratiques

### Répartition des rôles
| LLM | Rôle optimal |
|---|---|
| **Claude** (ici) | Sessions longues, mémoire, structure, maths, wiki |
| **Claude Code** | Exécution code sur la machine Linux |
| **Copilot GPT-4.5** | Cadrage, PDF, analyse documents longs |
| **Perplexity** | Recherche web, arXiv, publications récentes |

### Utiliser Copilot sur Linux sans copier-coller
Copilot M365 (licence pro) accessible via navigateur Linux :
```
https://copilot.microsoft.com
→ Compte professionnel @entreprise.com
```
⚠️ Les fichiers uploadés sont sur **SharePoint pro** — visible par l'IT.
→ Pour usage perso : créer un compte Microsoft **personnel** sur outlook.com

### Agent Copilot permanent
Créer un agent `Riemann_Lab` dans Copilot :
```
m365.cloud.microsoft → Nouvel agent → "Ignorer pour configurer →"
→ Nom, Instructions, Upload Handoff.md + prompts
→ Sauvegardé dans "Mes assistants" pour toutes les sessions
```

### Valider qu'un LLM a bien compris le contexte
Premier message après chargement du Handoff :
```
Résume en 5 points l'état actuel du projet
et dis-moi quelle est la priorité immédiate.
```
→ Si la réponse est correcte → continuer  
→ Sinon → re-uploader les fichiers

---

## 🧪 Diagnostic — Méthode scientifique

### Avant de patcher du code C
1. **Mesurer d'abord** le biais exact (Python pur, sans toucher le C)
2. **Décomposer** chaque composant séparément (theta, somme, C0, C1)
3. **Identifier** la source avant de coder
4. **Tester le patch** sur une grille t ∈ [300, 650] avant tout run long
5. **Toujours avoir un `git checkout fichier.c`** de secours

### One-liner de diagnostic biais Z_mpfr
```bash
python3 -c "
import math, mpmath as mp
mp.mp.dps = 50
# ... (voir Handoff.md section diagnostic)
"
```

### Leçon apprise — nuit 28-29 mai 2026
Le biais Z_mpfr (~1e-3) n'était **pas un bug de code** mais une **limitation mathématique** :
- RS tronqué à C0+C1 → précision max ~1e-3
- mpmath.siegelz utilise bien plus de termes
- Solution : wrapper Python/C appelant mpmath.siegelz directement
- `mpc_zeta` absent dans libmpc 1.3.1 — ne pas chercher à l'utiliser

---

## ⚠️ Pièges connus

| Piège | Symptôme | Solution |
|---|---|---|
| Mauvaise branche Git | Fichiers C absents dans le dossier | `git checkout Riemann_Lab_C && git pull` |
| `plt.show()` dans un script non-interactif | Bloque la génération de logs | Toujours `plt.savefig()` + `plt.close()` |
| BLAS thread contention | CPU scalar > batch en mode concurrent | Benchmarker en isolation |
| `mpc_zeta` non disponible | Erreur linkage | Utiliser wrapper mpmath à la place |
| Test sur t < 300 pour valider Illinois C | Toujours 0% Illinois C pur | Tester sur t ∈ [300, 650] |
| `sudo npm install -g` | EPERM chmod au lancement (fichiers root) | `npm config set prefix ~/.npm-global` puis install sans sudo |
| ccusage en "Compact Mode" | Colonnes cache/total masquées | Élargir la fenêtre du terminal avant de lancer |
| Croire que ccusage montre le restant | ccusage = passé seulement | Voir le restant : Settings → Usage ou `/status` |
| Charger des PDF bruts | Cache Read explose, fenêtre 5h vidée | Convertir en `.md` avant de charger |

---

*Guide vivant — ajouter une entrée à chaque conseil utile découvert*  
*30 mai 2026 — 322 lignes*
