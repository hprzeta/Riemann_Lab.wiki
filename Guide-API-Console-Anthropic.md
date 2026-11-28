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

Ensuite : coller l'URL de la vidéo, cliquer sur **Traduire**. 🟡 le lancement par `zeta-traducteur` (ouverture de Chrome, lecture du fichier) n'est pas encore confirmé par un essai ; le fichier de clé, lui, a été vérifié (droits 700 et 600, 125 octets, contenu jamais lu).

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
- Le texte est découpé en **tokens** (morceaux de mots). On paie les tokens envoyés *et* les tokens reçus. Le tarif par modèle est sur la page **Pricing** : **non vérifié ici**, ne retiens aucun prix de ce guide.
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

Réflexe avant chaque nouvelle traduction : « combien d'appels ? ». Pour la vidéo test : environ 19. Pour un essai moins cher : limiter aux 120 premiers segments.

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
URL YouTube ─▶ sous-titres anglais (1107 segments)
              ─▶ lots de 60 lignes ─▶ API Claude (clé dans l'environnement)
              ─▶ français ─▶ .srt + .md ─▶ lecture Chrome ou MP3 (Piper, local)
```

| Fichier | Rôle |
|---|---|
| `traduire_video.py` | Récupère les sous-titres, traduit par lots, écrit `.srt` et `.md` |
| `app.py` | Petite page web locale (Flask, adresse `127.0.0.1` : visible de ce PC seulement) |
| `audio_mp3.py` | Voix française Piper, encodage MP3, aucun envoi en ligne |

### Se passer de clé longue durée

Les options « Aucune clé requise » de l'étape 5 (connexion par l'outil `ant`, fédération d'identité de charge de travail) donnent des identifiants à durée courte. La Console les recommande pour les usages sérieux. 🟡 non testées : à explorer plus tard, pas nécessaires pour un usage perso en local.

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

## Tableau de validation

| Point | Statut |
|---|---|
| Parcours Console décrit (organisation, crédits, tableau de bord, clés) | 🟢 vu à l'écran |
| Essai réel de traduction + MP3 | 🟢 réalisé et écouté |
| Tarifs et coût du test | 🟡 non vérifiés |
| Recharge automatique désactivée | 🟡 à confirmer |
| Expiration « Jamais » | 🟡 risque accepté, à revoir |
| Clé rangée dans `~/.config/zeta-secrets/` (700 / 600) | 🟢 droits et taille vérifiés, contenu non lu |
| Lancement par `zeta-traducteur` + ouverture de Chrome | 🟡 non confirmé par un essai |
| Exemple Python du niveau 5 | 🟡 non exécuté |

## Pour continuer

- Correction automatique des noms propres dans la traduction (demandée à Claude Code le 28/11/2026).
- Choix d'autres langues cibles.
- Voix calée sur les horodatages de la vidéo.

Sources officielles à consulter : https://docs.claude.com et https://support.claude.com (rubriques API, clés, facturation).

---
*Mis à jour le 2026-11-28 — 302 lignes*
