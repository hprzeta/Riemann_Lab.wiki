# Guide débutant : l'API Anthropic et la Console

Projet TOOLS ZETA · session du 28/11/2026 · public : débutant complet en API, du plus simple au plus avancé.
Les secrets sont masqués : `[API-KEY]` (clé API), `[E-MAIL]` (adresse du projet).

Légende des statuts : 🟢 vu à l'écran ou documenté · 🟡 à vérifier avant de s'y fier · 🔴 erreur ou risque.

---

## En 30 secondes

| Question | Réponse |
|---|---|
| Pourquoi une clé API ? | Mon application (le traducteur) parle à Claude par programme. La clé prouve qui paie. |
| Où la créer ? | Dans la Console : menu **Clés → Clés API → Créer une clé**. 🟢 |
| Est-ce gratuit ? | Non. L'API se paie en crédits achetés à part de l'abonnement Claude. 🟢 |
| Où mettre la clé ? | Seulement dans le fichier privé `~/.config/zeta-secrets/anthropic.env` (droits 600), créé par `zeta-cle-installer`. Jamais dans le code, Git, le wiki, un chat. |
| Si elle fuit ? | La révoquer dans la Console, en créer une autre. |
| Combien ça coûte ? | Le traducteur affiche une **jauge** (estimation locale) ; la facture réelle est dans la Console. Voir le niveau 6. |

---

## Niveau 0 : comprendre les mots

Quatre choses qui se ressemblent mais qui sont séparées :

| Nom | À quoi ça sert | Comment on paie |
|---|---|---|
| **Claude.ai** | Discuter avec Claude dans le navigateur ou l'application | Abonnement |
| **Claude Code** | Outil dans le terminal de VS Code qui écrit et lance du code | Connexion avec l'abonnement (`/login`) |
| **API** | Faire appeler Claude par *un programme* (le mien) | Crédits, à l'usage 🟢 |
| **Console** | Le site de gestion de l'API : crédits, clés, usage | (pas de coût propre) |

Image simple : l'API est un **robinet**, la clé API est le **badge** qui ouvre le robinet, les crédits sont la **cuve d'eau** (on la remplit en payant), la Console est le **tableau de bord** de la maison.

Pourquoi on en a eu besoin : l'application « traducteur de vidéo » envoie les sous-titres anglais à Claude et récupère le français. Claude Code, lui, utilise ton abonnement et ne peut pas prêter ce badge à mon programme. Il a donc fallu un compte Console, des crédits et une clé. 🟢

---

## Niveau 1 : ce qu'on a fait pas à pas dans la Console

Adresse vue dans le navigateur : `platform.claude.com` (page « Claude Console »). Claude Code avait donné l'ancienne adresse `console.anthropic.com`. 🟡 non testée : utilise celle qui s'affiche à l'écran.

### Étape 1. Créer l'organisation

Au premier passage, la Console affiche une page **« Create organization »**. C'est une étape obligatoire : une *organisation* est ton espace de compte (ici individuel, une seule personne). Elle enchaîne tout de suite sur l'achat de crédits.

> Piège rencontré : on cherchait « API keys » alors qu'on était *encore* dans cette étape. Les clés ne sont visibles qu'après. 🟢

### Étape 2. Les crédits

Page **« Achetez des crédits d'utilisation pour commencer »** :

| Choix affiché | Remarque |
|---|---|
| 5 $US « Pour débuter » | Minimum, suffisant pour une première intégration (texte de la page) 🟢 |
| 20 $US « Recommandé » | |
| 100 $US « Pour évoluer » | |
| Autre | Montant libre, 5,00 $US minimum |

- Paiement par carte, Apple Pay ou Google Pay, plus une adresse de facturation.
- Pour 5 $ de crédits, la page affichait 1,00 $ de taxes estimées, soit 6,00 $ au total. 🟢
- Les crédits expirent **1 an après l'achat**. 🟢
- Le bouton **« Ignorer pour le moment »** crée l'organisation sans payer, mais sans crédit les appels échouent.
- **Le paiement se fait toujours à la main, par toi.** Claude ne saisit jamais de numéro de carte.

### Étape 3. Le tableau de bord

Après l'étape 2, on arrive sur le **Tableau de bord**. Ce qu'on y a vu : 🟢

- **Crédits de l'organisation** : 15,00 $US.
- **La recharge automatique est activée** (texte vert) : quand le solde baisse, la Console rachète des crédits toute seule. À surveiller : voir le niveau 4.
- **Dépenses ce mois-ci** : 0,00 $US, sur une « limite de palier » de 500 $US qui se réinitialise le 1er du mois.

### Étape 4. Aller sur la page des clés

Menu de gauche : **Clés** (rubrique « Organisation »). Dans cette rubrique : *Clés API*, *Comptes de service*, *Identité de charge de travail*, *App integrations (bêta)*. Il nous faut **Clés API** ; la liste affichait « 0 » clé. 🟢

### Étape 5. « Créer une clé » et choisir où le code tourne

Une première fenêtre demande **« Où votre code s'exécute-t-il ? »** :

| Choix | Pour qui | Clé API ? |
|---|---|---|
| Votre propre ordinateur | Connexion avec l'outil `ant` (ligne de commande) | « Aucune clé requise » |
| Cloud ou Kubernetes | AWS, Google Cloud, Azure | « Aucune clé requise » |
| Pipeline CI | Exécution automatique de tests | « Aucune clé requise » |
| **Ailleurs** | Tout autre programme, **dont le nôtre** | **Oui, une clé** |

On a pris **Ailleurs**, parce que `app.py` attend une clé dans `ANTHROPIC_API_KEY`. Les trois autres options passent par une connexion et ne donnent pas de clé. 🟢

### Étape 6. Le formulaire de la clé

| Champ | Valeur choisie | Explication |
|---|---|---|
| Nom | `traducteur` | Juste pour t'y retrouver dans la liste |
| Expire | **Jamais** | Choix de hprzeta, voir encadré |
| Compte associé | ton compte | Les appels sont faits en ton nom |
| Portée | Espace de travail par défaut | La clé ne marche que dans cet espace et ne peut pas utiliser l'Admin API |

Les choix d'expiration proposés : 3 heures, 1 jour, 7 jours, 30 jours, Personnalisé, Jamais. 🟢

> **Encadré. Pourquoi « Jamais » mérite de l'attention.** La Console affiche elle-même un avertissement orange : une clé sans date de fin est plus risquée si elle fuit. L'option prudente était 7 jours (la valeur proposée par défaut). Choix retenu : « Jamais », pour ne pas revenir sur la page. C'est acceptable à condition de respecter le niveau 3. 🟡 décision à revoir si la clé est un jour copiée ailleurs.

### Étape 7. Copier la clé

Après « Créer une clé », la clé (elle commence par `sk-ant-`) s'affiche **une seule fois**. Il faut la copier tout de suite. Si on la perd, on ne la retrouve pas : on en crée une autre. 🟢

### Étape 8. Ranger la clé dans un fichier privé

Dans un **terminal normal** de VS Code (bouton **+** du panneau Terminal), pas dans le chat de Claude Code :

```bash
zeta-cle-installer
```

L'alias lance le script `scripts/tools/zeta_cle_installer.sh`. Il demande la clé **sans rien afficher**, vérifie qu'elle commence par `sk-ant-`, puis l'écrit dans `~/.config/zeta-secrets/anthropic.env`.

| Élément | Choix | Pourquoi |
|---|---|---|
| Dossier `~/.config/zeta-secrets/` | droits `700` | Seul ton compte y entre |
| Fichier `anthropic.env` | droits `600`, une seule ligne `ANTHROPIC_API_KEY=…` | Seul ton compte le lit |
| Dossier voisin de `~/.config/zeta/`, pas dedans | | La sauvegarde nocturne (`zeta_backup_horsgit.sh`, jeu 7) copie `~/.config/zeta/` chez Proton **sans chiffrement** : la clé y serait partie. 🟢 vérifié dans le script |

Limite à connaître : les droits `600` empêchent les **autres comptes** de lire le fichier, pas un programme qui tourne sous ton propre compte. 🟡

Ensuite, on lance le traducteur :

```bash
zeta-traducteur
```

| Ce que fait l'alias | Détail |
|---|---|
| Lit la clé | Dans le fichier ci-dessus, sans l'afficher ; refuse de démarrer si les droits ne sont pas `600` |
| Lance le serveur | Seul le serveur reçoit la clé ; adresse `http://127.0.0.1:5000` |
| Ouvre le navigateur | Chrome (navigateur par défaut), page du traducteur |
| `Ctrl+C` | Arrête le serveur |
| Serveur déjà actif | Ouvre seulement la page |

Ensuite : coller l'URL de la vidéo, cliquer sur **Traduire**. 🟢 le lancement par `zeta-traducteur` (lecture du fichier de clé, appels API réels) est confirmé par les essais du 28 au 29/11/2026 (traduction de 120 segments, puis fiche) ; le fichier de clé a été vérifié (droits 700 et 600, 125 octets, contenu jamais lu). 🟡 l'ouverture automatique de Chrome par l'alias n'a pas été vérifiée par Claude Code.

### Étape 9. Résultat de l'essai réel (28/11/2026)

| Point | Résultat |
|---|---|
| Vidéo | 1107 segments de sous-titres anglais |
| Traduction | Terminée sans segment resté en anglais 🟢 |
| Durée | 8 à 10 minutes, par lots de 60 lignes |
| Sorties | `.srt`, `.md` horodaté, lecture Chrome, MP3 local (écouté et validé par hprzeta) |
| Défauts | Noms propres mal écrits par les sous-titres automatiques de YouTube (par exemple « Entropic » pour Anthropic) 🟡 |
| Coût réel du test | **Non vérifié** : à lire dans Console > Dépenses et utilisation |

---

## Niveau 2 : les idées derrière

### La variable d'environnement

Une variable d'environnement est un **post-it collé sur un processus** : le programme lancé la lit, rien d'autre. La clé n'est écrite dans aucun fichier du projet. Le programme la lit avec `os.environ["ANTHROPIC_API_KEY"]`. L'alias `zeta-traducteur` colle ce post-it **seulement sur le serveur** qu'il lance, en la lisant dans le fichier privé de l'étape 8.

### Le modèle, les tokens, le coût

- Chaque appel indique un **modèle**. Le traducteur utilise `claude-fable-5-2`. 🟢 (vu dans le code)
- Le texte est découpé en **tokens** (morceaux de mots). On paie les tokens envoyés *et* les tokens reçus. Le tarif par modèle est sur la page **Pricing** : les deux prix du traducteur sont relevés au niveau 6 (**non vérifiés** dans la Console, à ne pas retenir sans les confirmer).
- Le traducteur envoie **60 lignes numérotées par appel** : 1107 segments font environ 19 appels. Les petits lots évitent les réponses trop longues et permettent de ne refaire qu'un lot en cas d'erreur.

### Limites

- **Limite de palier** (500 $US/mois vue sur le tableau de bord) : plafond de dépense de ton niveau de compte. 🟢
- **Limites de débit** (nombre d'appels par minute) : existent, non rencontrées ici. 🟡

---

## Niveau 3 : protéger la clé

| Règle | Pourquoi |
|---|---|
| Jamais dans le code ni dans un fichier suivi par Git | Un dépôt public ou un wiki public expose la clé à tout le monde |
| Jamais dans le chat (Claude.ai, Claude Code) | Elle resterait dans l'historique de la conversation |
| Jamais dans une capture d'écran | Idem |
| Une copie dans un gestionnaire de mots de passe | Elle ne se réaffiche pas dans la Console |
| Terminal normal, pas Claude Code, pour `zeta-cle-installer` | Claude Code enverrait la saisie dans la conversation |
| Fichier privé hors des dossiers sauvegardés | `~/.config/zeta-secrets/` (700) n'est repris par aucune sauvegarde ; ne jamais y ajouter de lien depuis `~/.config/zeta/` |

**Les alias** (installés par `scripts/tools/installer_alias_tools_zeta.sh`) :

```bash
zeta-cle-installer   # une fois : range la clé (saisie invisible)
zeta-traducteur      # lance le serveur et ouvre Chrome
```

La clé n'est écrite ni dans `~/.bashrc`, ni dans l'historique des commandes, ni dans le dépôt. Le dépôt de PDF et de pages du site est protégé par un contrôle : `depot_projet_site_zeta.sh` refuse tout fichier contenant une chaîne qui ressemble à une vraie clé (`sk-ant-` suivi d'au moins 20 caractères). 🟢 testé avec une fausse clé

### Si la clé a fuité ou si tu as un doute

1. **Console > Clés > Clés API** : désactiver ou supprimer la clé `traducteur` (c'est immédiat).
2. En créer une nouvelle (étapes 5 à 7).
3. Regarder **Dépenses et utilisation** pour vérifier qu'aucune dépense inconnue n'est apparue.
4. Si elle a été poussée sur GitHub : la révoquer *d'abord*, nettoyer l'historique ensuite (skill `riemann-security-review`).

---

## Niveau 4 : surveiller les dépenses

| Où | Quoi regarder | Statut |
|---|---|---|
| Console > **Dépenses et utilisation** | Consommation par jour et par modèle ; c'est là qu'on lit le vrai coût du traducteur | 🟡 page non ouverte dans cette session |
| Console > Paramètres (rubrique Facturation) | État de la **recharge automatique** (désactiver si on veut que le solde soit un plafond) | 🟡 vu « activée » sur le tableau de bord ; désactivation à confirmer |
| Tableau de bord | Solde de crédits et dépenses du mois | 🟢 |

Réflexe avant chaque appel payant : regarder la **jauge** du traducteur (niveau 6) et se demander « combien d'appels ? ». Pour la vidéo test : environ 19 pour une traduction entière. Pour un essai moins cher : le champ **« Essai : N premiers segments »**.

---

## Niveau 5 : pour aller plus loin

### Appeler Claude en 5 lignes (exemple, non testé ici)

```python
import anthropic

client = anthropic.Anthropic()  # lit ANTHROPIC_API_KEY dans l'environnement
rep = client.messages.create(
    model="claude-fable-5-2",
    max_tokens=200,
    messages=[{"role": "user", "content": "Traduis en français : Hello, world."}],
)
print(rep.content[0].text)
```

### Architecture du traducteur

```
URL YouTube ─▶ sous-titres anglais (gratuit) ─▶ texte source .md
   ├─▶ lots de 60 lignes ─▶ API Claude ─▶ français ─▶ .srt + .md
   │        puis lecture dans Chrome ou MP3 (Piper, local)
   └─▶ 1 appel ─▶ fiche de cours .md ─▶ PDF
(la clé n'est lue que par le serveur ; chaque appel alimente la jauge)
```

| Fichier | Rôle |
|---|---|
| `traduire_video.py` | Récupère les sous-titres, traduit par lots, écrit les `.srt` et `.md` |
| `app.py` | Petite page web locale (Flask, adresse `127.0.0.1` : visible de ce PC seulement) |
| `audio_mp3.py` | Voix française Piper, encodage MP3, aucun envoi en ligne |
| `jauge.py` + `jauge_tarifs.json` | Jauge de dépense (estimation), tarifs, budget, confirmation à 100 % |
| `fiche.py` | Fiche de cours : un seul appel par vidéo, plan imposé |
| `fiche_pdf.py` | Fiche en PDF (ReportLab) |
| `noms.py` | Nom de base commun des fichiers d'une vidéo |
| `test_*.py` | Tests avec faux client : aucun appel réel, aucune clé |

### Se passer de clé longue durée

Les options « Aucune clé requise » de l'étape 5 (connexion par l'outil `ant`, fédération d'identité de charge de travail) donnent des identifiants à durée courte. La Console les recommande pour les usages sérieux. 🟡 non testées : à explorer plus tard, pas nécessaires pour un usage perso en local.

---

## Niveau 6 : utiliser le traducteur au quotidien

La page du traducteur (`http://127.0.0.1:5000`) propose trois actions, un champ d'essai et une jauge.

### Les trois boutons

| Bouton | Ce qu'il fait | Coût |
|---|---|---|
| **Transcrire** | Lit les sous-titres anglais de la vidéo et enregistre le texte source (`.md`) | **Gratuit** : aucun appel à l'API Anthropic 🟢 |
| **Traduire** | Traduit les sous-titres en français, par lots de 60 lignes (modèle `claude-fable-5-2`) | **Payant** : 1 appel par lot de 60 segments |
| **Créer la fiche** | Rédige une fiche de cours en français (modèle `claude-sonnet-5-5`), puis son PDF | **Payant** : **1 seul appel** par vidéo, sans relance automatique 🟢 |

Le champ **« Essai : N premiers segments »** limite la traduction aux N premiers segments : 120 segments font 2 appels. Vide = vidéo entière. 🟢 testé en réel (2 appels)

### Le marque-page « Envoyer à Zeta »

Il évite de copier-coller le lien : un clic sur une page YouTube ouvre le traducteur et lance la **transcription gratuite**.

**Installer (une seule fois)**
1. Affiche la barre de favoris de Chrome : `Ctrl` + `Maj` + `B`.
2. Sur la page du traducteur, glisse le lien bleu **Envoyer à Zeta** dans la barre (clic maintenu, puis déposer). Un simple clic ne l'installe pas.
3. Sinon : clic droit sur la barre, **Ajouter une page…**, nom `Envoyer à Zeta`, URL `javascript:void(window.open('http://127.0.0.1:5000/?url='+encodeURIComponent(location.href)))`.

**Utiliser**
1. Lance le serveur (`zeta-traducteur`).
2. Ouvre une **vidéo YouTube** dans un onglet.
3. Clique le favori **depuis cet onglet** (jamais depuis le traducteur lui-même : il enverrait sa propre adresse).

Chrome peut bloquer la nouvelle fenêtre : l'icône « fenêtres bloquées » dans la barre d'adresse permet de l'autoriser. 🟡 le clic réel depuis YouTube n'a pas été vu ; l'adresse qu'il ouvre, elle, est testée.

### La jauge de consommation

Une barre en haut de la page affiche « X € dépensés / 12 € · NN % · **estimation locale** ». Elle lit les jetons réellement consommés dans la réponse de chaque appel et les multiplie par le tarif.

| Zone | Couleur |
|---|---|
| jusqu'à 50 % du budget | verte |
| de 50 % à 80 % | orange |
| au-delà de 80 % | rouge |

| Modèle | Entrée (US$ par million de jetons) | Sortie |
|---|---|---|
| `claude-fable-5-2` (Claude Fable 5.2) | 8 | 40 |
| `claude-sonnet-5-5` (Claude Sonnet 5.5) | 2 | 10 |

🟡 **Non vérifié dans la Console.** Source : `https://platform.claude.com/docs/en/about-claude/pricing`, lue le 28/11/2026 (la page n'affiche pas de date). Les identifiants d'API sont, eux, vérifiés sur `https://platform.claude.com/docs/en/about-claude/models/overview`. D'après ces prix, Fable 5.2 coûte 4 fois plus cher que Sonnet 5.5 : le choix du modèle de traduction reste à décider.

- **Taux US$ vers €** : réglé à **1,0**, valeur prudente qui surestime plutôt la dépense en euros (réglable dans `jauge_tarifs.json`). 🟡
- **Recalibrer** : le bouton ouvre un champ où l'on saisit le montant dépensé lu dans **Console > Dépenses et utilisation** (en US$). L'écart corrige le cumul, et l'historique des recalibrages est gardé. **À faire dès le premier lancement** : la jauge part de 0 et ignore ce qui a été dépensé avant elle. 🟢
- **À 100 %** : plus aucun appel sans confirmation explicite (bouton « Continuer quand même »). Pendant une traduction, dès que la jauge atteint 100 %, elle s'arrête **avant l'appel suivant** (elle ne devine pas le coût de l'appel à venir). 🟢 testé avec un faux client
- **Où est le cumul ?** `~/.local/share/zeta-traducteur/jauge.json` (droits 600), hors du dépôt et hors de `~/.config/zeta/` (que la sauvegarde copie chez Proton sans chiffrement). 🟢
- **Limite** : c'est une estimation. La facture réelle est celle de la Console, qui fait foi.

### La fiche de cours

Le bouton **Créer la fiche** produit, en un seul appel, une fiche en français qui reprend le plan d'une fiche de référence : réponse directe en 5 lignes, rappels, développement, **statuts** (théorème prouvé, conjecture, heuristique, observation numérique…), à retenir, exercices. Les horodatages de la vidéo sont cités dans le texte, et tout ajout du modèle doit commencer par « Précision hors vidéo : ».

| Point | Détail |
|---|---|
| Frontmatter, `statut: généré, non vérifié`, pied de page | Écrits **par le code**, jamais par le modèle |
| Chaîne et date de la vidéo | « non renseignée » : elles ne sont pas dans les sous-titres et ne sont pas inventées |
| Coût mesuré (essai réel du 29/11/2026) | 1 appel, 9 306 jetons d'entrée, 6 683 de sortie, soit **environ 0,085 €** d'après la jauge 🟢 mesuré, 🟡 à comparer à la Console |
| Plafond de sortie | 8 000 jetons ; s'il est atteint, la page affiche **« RÉPONSE TRONQUÉE »** et le fichier porte `reponse_tronquee: oui` 🟢 testé avec un faux client |
| Vidéo trop longue | Au-delà de 120 000 caractères de transcription, refus **avant** tout appel |
| Double clic | Une seconde demande pour la même vidéo est refusée tant que la première tourne |
| PDF | En-tête et pied de page datés, auteur hprzeta. **Limite : les formules restent en LaTeX brut** (ReportLab ne les compose pas) ; le `.md` est la référence |

> **Une fiche générée n'est pas vérifiée.** Dans l'essai réel, les sous-titres de la vidéo donnaient « 710/(2π) = 113.000095 », alors que le calcul donne 113,0000096. Le modèle a recopié la valeur, et la fiche la répète à trois endroits, dont un exercice. Toujours relire les chiffres avant de s'y fier. 🔴

### Où sont les fichiers, et comment ils s'appellent

Tous les fichiers d'une vidéo partagent un **nom de base** : `AAAAMMJJ_<identifiant de la vidéo>_<titre-court>`. L'identifiant de 11 caractères est la clé : il permet de tout retrouver.

| Fichier | Nom | Dossier (sur ce PC) |
|---|---|---|
| Texte source anglais | `<base>_en.md` | `md/tools/transcriptions/` |
| Fiche française | `<base>_fr.md` | `md/tools/fiches/` |
| PDF de la fiche | `<base>_fr.pdf` | `pdf/tools/fiches/` |
| Traduction | `<base>_fr.srt` et `<base>_fr.md` | dossier de téléchargement du navigateur |
| MP3 | `<base>_fr.mp3` | dossier de téléchargement du navigateur |

- Le **titre court** vient du titre de la fiche : minuscules, sans accents, 40 caractères au plus. Sans fiche, le nom n'a pas de titre court.
- Le MP3 n'est pas enregistré par le serveur : seul le **nom du téléchargement** suit la règle. Un texte chargé depuis un fichier n'a pas d'identifiant de vidéo et garde le nom `traduction_fr.mp3`.
- Une fiche régénérée avec un titre différent crée de nouveaux fichiers à côté des anciens. Les fichiers créés avant le 29/11/2026 gardent leur ancien nom (sans titre court).
- 🟡 Le nom avec titre court est testé avec un faux client, mais n'a pas encore été vu sur le serveur réel.

---

---

## Glossaire

| Mot | Sens |
|---|---|
| API | Porte d'entrée pour qu'un programme utilise Claude |
| Console | Site de gestion de l'API (crédits, clés, usage) |
| Organisation | Ton espace de compte dans la Console |
| Espace de travail | Sous-division de l'organisation ; ici « Default » |
| Clé API | Mot de passe d'un programme ; commence par `sk-ant-` |
| Crédit | Solde prépayé consommé par les appels |
| Token | Morceau de mot, unité de facturation |
| Variable d'environnement | Valeur attachée à un terminal, lisible par ses programmes |
| SDK | Bibliothèque qui simplifie les appels (ici `anthropic`) |
| SRT | Format de sous-titres horodatés |
| Segment | Une ligne de sous-titre avec son horodatage |
| Transcription | Texte des sous-titres d'une vidéo, sans traduction |
| Fiche de cours | Résumé restructuré d'une vidéo, en français, avec statuts mathématiques |
| Jauge | Barre d'estimation de la dépense, calculée localement (la Console fait foi) |
| Recalibrer | Aligner la jauge sur le montant lu dans la Console |
| Piper | Moteur de voix qui tourne sur ton PC |

## Erreurs fréquentes

| Symptôme | Cause probable | Remède |
|---|---|---|
| « Je ne vois pas de clé » | On est encore dans « Create organization » | Finir ou ignorer l'achat, puis Clés > Clés API |
| `Clé absente : lance d'abord zeta-cle-installer` | Le fichier `~/.config/zeta-secrets/anthropic.env` n'existe pas | Lancer `zeta-cle-installer` |
| `Droits … différents de 600 : arrêt` | Les droits du fichier ont changé | `chmod 600 ~/.config/zeta-secrets/anthropic.env` |
| `Serveur déjà actif` et la page ne se charge pas | Un ancien serveur occupe le port 5000 | `Ctrl+C` dans son terminal, puis relancer `zeta-traducteur` |
| Erreur d'authentification | Clé fausse, tronquée ou supprimée | En créer une autre |
| Erreur de crédit insuffisant 🟡 | Solde à 0 | Ajouter des fonds dans la Console |
| Pas de ligne `Running on` | Mauvais dossier ou erreur Python | Coller l'erreur (sans la clé) à Claude |
| Clé perdue | Elle ne s'affiche qu'une fois | Créer une nouvelle clé |
| « L'adresse reçue n'est pas une vidéo YouTube » | Le favori a été cliqué ailleurs que sur un onglet YouTube | Le cliquer depuis l'onglet de la vidéo |
| « Cette vidéo n'a aucun sous-titre anglais » | Pas de piste de sous-titres anglais | Choisir une autre vidéo |
| « YouTube bloque la requête » | Blocage temporaire depuis cette machine | Réessayer plus tard |
| « Budget atteint » + bouton « Continuer quand même » | La jauge est à 100 % | Vérifier la Console, recalibrer, ou confirmer en connaissance de cause |
| « Transcription trop longue » | Plus de 120 000 caractères | Aucun appel n'a été fait ; choisir une vidéo plus courte |
| « Une fiche est déjà en cours pour cette vidéo » | Double clic | Attendre la fin de la première fiche |
| « RÉPONSE TRONQUÉE » | La fiche a atteint le plafond de 8 000 jetons | Fiche incomplète : ne pas s'y fier |
| La jauge affiche 0 alors qu'on a déjà dépensé | Elle n'a pas été recalibrée | Bouton **Recalibrer** avec le montant de la Console |

## Tableau de validation

| Point | Statut |
|---|---|
| Parcours Console décrit (organisation, crédits, tableau de bord, clés) | 🟢 vu à l'écran |
| Essai réel de traduction + MP3 | 🟢 réalisé et écouté (28/11/2026) |
| Essai réel du champ « Essai », 120 segments, 2 appels | 🟢 réalisé (28/11/2026) |
| Tarifs (Fable 5.2 : 8/40, Sonnet 5.5 : 2/10 US$ par million) | 🟡 relevés sur la page officielle, non vérifiés dans la Console |
| Coût du test de traduction | 🟡 non vérifié : à lire dans la Console |
| Recharge automatique désactivée | 🟡 à confirmer |
| Expiration « Jamais » | 🟡 risque accepté, à revoir |
| Clé rangée dans `~/.config/zeta-secrets/` (700 / 600) | 🟢 droits et taille vérifiés, contenu non lu |
| Lancement par `zeta-traducteur`, lecture de la clé dans le fichier, appels API réussis | 🟢 vérifié (traduction et fiche réelles) |
| Ouverture automatique de Chrome par l'alias | 🟡 non vérifiée par Claude Code |
| Transcription gratuite (333 segments, sous-titres manuels) | 🟢 testée dans Chrome, aucun appel API |
| Marque-page « Envoyer à Zeta » | 🟡 l'adresse qu'il ouvre est testée ; le clic depuis YouTube non |
| Jauge : affichage, recalibrage, confirmation à 100 % | 🟢 affichage et recalibrage vus dans Chrome ; 🟡 confirmation et couleurs orange/rouge testées avec faux client seulement |
| Fiche de cours (1 appel réel, 0,085 € estimés) | 🟢 générée ; 🔴 une valeur fausse recopiée des sous-titres ; 🟡 non relue en entier |
| Détection de troncature, nom avec titre court, MP3 nommé | 🟡 testés avec faux client, pas en réel |
| Exemple Python du niveau 5 | 🟡 non exécuté |

## Pour continuer

- Correction automatique des noms propres dans la traduction (demandée à Claude Code le 28/11/2026).
- Choix d'autres langues cibles.
- Voix calée sur les horodatages de la vidéo.
- Formules composées dans le PDF des fiches (pandoc et lualatex plutôt que ReportLab).
- Choix du modèle de traduction (Fable 5.2 ou Sonnet 5.5, selon le prix et la qualité).
- Copie serveur du MP3 ; sauvegarde des fiches et PDF.

Sources officielles à consulter : https://docs.claude.com et https://support.claude.com (rubriques API, clés, facturation).

---
*Mis à jour le 2026-11-29 — 424 lignes*
