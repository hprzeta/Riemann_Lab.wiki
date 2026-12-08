> **Fichier :** Migration-PC4-Compaq-CQ58-20260816.md · **Dossier :** wiki racine
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-11-15 (note §7 : clé privée remplacée, O8b) · 2026-08-16

# Migration PC4 (`zeta-secure`) — Dell Dimension 4500 → Compaq CQ58

> Journal complet de la migration matérielle du bastion VPN, suite à 2 crashes
> matériels isolés sur l'ancien PC4 en moins de 16h (voir
> [[JOURNAL]], entrée du 16/08/2026 « Incident : crash matériel isolé PC4 »). Document
> de référence à consulter en cas de nouvelle migration/réinstallation du bastion. Lié à
> [[Architecture-Cluster-Zeta]], [[Guide-Linux-Commandes]] et
> [[Diagnostic-WireGuard-Hotspot]].

---

## 1. Contexte — pourquoi cette migration

**Investigation du 16/08 matin** (détail complet : [[JOURNAL]], entrée du 16/08/2026) :
- PC4 trouvé éteint, `WARNING: / was not properly unmounted` au boot → coupure brutale
- Éliminé : pas un arrêt volontaire, pas une coupure secteur générale (PC2/PC3 sur
  la même prise n'ont rien eu), pas un crash récurrent connu (1er du genre)
- **2ᵉ crash matériel dans la même journée** (~08:22 puis ~12:32), confirmé par
  deux occurrences successives de `not properly unmounted` dans `/var/log/messages`
  et par `last` (`shutdown`/`reboot` propres absents entre les deux)
- Hypothèse retenue : alimentation (PSU) du Dell Dimension 4500 en fin de vie
  (matériel de 2002, 24 ans)

**Décision** : mettre l'ancien PC4 de côté (pas de réparation immédiate), migrer
le rôle de bastion VPN vers un portable Compaq CQ58 disponible, plus fiable.

---

## 2. Matériel cible

```
Modèle          : Compaq CQ58 Notebook PC
Numéro produit   : C6J40EA#ABF
Processeur       : Intel Celeron B830 @ 1.80GHz (dual-core)
Mémoire          : 4 GB
BIOS             : InsydeH2O, version F.39
Disque           : Hitachi 698 Go (sd0)
```
> Repéré via le BIOS (`Configuration du système` → `Principal`) avant installation.

---

## 3. Préparation de la clé USB (Ventoy)

Le disque interne de l'ancien PC4 n'avait pas de port USB exploitable pour boot ;
utilisation d'une clé **Ventoy** déjà en service pour d'autres ISO (Ubuntu).

### Téléchargement de l'ISO OpenBSD (même version que l'ancien PC4)
```bash
cd ~/Téléchargements
curl -O https://cdn.openbsd.org/pub/OpenBSD/7.9/amd64/install79.iso
```

### Copie sur la clé Ventoy
**Difficulté rencontrée** : mauvais chemin de montage supposé.
```bash
cp ~/Téléchargements/install79.iso /run/media/riemann/Ventoy/
# → cp: impossible de créer le fichier standard '/run/media/riemann/Ventoy/':
#   Aucun fichier ou dossier de ce nom
```
**Solution** — trouver le vrai point de montage :
```bash
lsblk -f | grep -i ventoy
# → sdc1 exfat  Ventoy  4E21-0000  191,1G  20%  /media/riemann/Ventoy
```
Puis copie au bon endroit (sans le `run/` initial) :
```bash
cp ~/Téléchargements/install79.iso /media/riemann/Ventoy/
```
> ISO déposé **à la racine** de la clé (pas de sous-dossier), pour fiabilité
> maximale — Ventoy gère moins bien certains OS non-Linux en sous-dossier.

---

## 4. Boot et installation OpenBSD

### Accès au BIOS et priorité de boot
Menu `Configuration du système` → `Options d'amorçage` → sélectionner la clé USB.

### Menu Ventoy
Choix : **Normal** (mode par défaut ; GRUB2 uniquement en secours si Normal échoue).

### Écran d'accueil installeur → shell `#`
**Difficulté** : après un premier `Ctrl+C` accidentel (tentative de changer le
clavier trop tôt), l'installeur est resté bloqué en shell `#` sans réagir aux
commandes tapées.
**Solution** : redémarrage complet, reboot sur Ventoy, choix `install79.iso` →
`Normal` → `I` (Install) proprement depuis le tout début.

### Disposition clavier
À l'invite `Choose your keyboard layout ('?' or 'L' for list)` :
```
fr
```
> Point d'attention pour la suite : ne JAMAIS interrompre l'installeur une fois
> lancé (`Ctrl+C`) — mieux vaut laisser une mauvaise réponse passer et corriger
> après coup que de redémarrer en plein milieu.

### Séquence de réponses (dans l'ordre)
| Question | Réponse | Note |
|---|---|---|
| System hostname | `zeta-secure` | cohérence cluster |
| Network interface | `re0` | interface filaire, même nom que l'ancien PC4 |
| IPv4 | `[IP_PC4]` | IP fixe identique à l'ancien PC4 (pas `autoconf`) |
| Netmask | `255.255.255.0` | |
| IPv6 | `none` | pas d'IPv6 fixe sur l'interface locale |
| Default IPv4 gateway | `[IP_BOX]` | IP de la box |
| Autre interface à configurer | `done` | une seule suffit |
| Domain name | *(vide)* | pas de domaine local |
| DNS nameservers | `9.9.9.9` | Quad9 (à défaut de connaître l'ancienne valeur PC4) |
| Root password | *(mot de passe défini)* | noté séparément, hors wiki |
| Start sshd by default | `yes` | **critique** — sans ça, plus d'accès SSH distant |
| Start X11/xenodm | `no` | bastion sans interface graphique |
| Setup a user | `yes`, login `hprzeta` | cohérence cluster |
| Allow root ssh login | `no` | bonne pratique sécurité |
| Disk to use | `sd0` (698 Go, Hitachi) | ⚠️ voir avertissement ci-dessous |
| Encrypt disk (ZFS crypt) | `no` | pas de passphrase à gérer au boot à distance |
| Partition scheme | GPT (`G`) | disque entier |
| Partition layout | auto layout | pas de personnalisation nécessaire |
| Autre disque à initialiser | `done` | |
| Sets location | `http` | |
| HTTP proxy | `none` | |
| HTTP server | `cdn.openbsd.org` | |
| Server directory | `pub/OpenBSD/7.9/amd64` (défaut) | |
| Sets à installer | tous sauf X11/jeux | voir ci-dessous |
| Time zone | `Europe/Paris` | |

### ⚠️ Danger identifié — identification du bon disque
Deux disques listés (`sd0`, `sd1`) : le disque interne **et la clé Ventoy elle-même**
apparaissent tous deux comme cibles possibles. Taper `?` pour voir le détail avant
de choisir :
```
sd1 = SSD Ventoy, 238,5 Go   → NE JAMAIS SÉLECTIONNER
sd0 = Hitachi, 698 Go        → disque interne, bon choix
```
> Une erreur ici aurait effacé la clé Ventoy elle-même. Toujours vérifier tailles
> avant de valider `sd0`/`sd1`.

### Sélection des sets — décocher X11 et jeux
**Difficulté** : retaper un nom de set déjà coché (`xbase79`) ne le décoche pas,
ça le recoche (bascule qui n'a pas d'effet visible si l'état visé == état actuel).
**Solution** — préfixer d'un `-` pour retirer explicitement :
```
Set name(s)? (or 'abort' or 'done') [done]
-xbase79.tgz -xetc79.tgz -xfont79.tgz -xserv79.tgz -xshare79.tgz -game79.tgz
```
Puis `done` une fois tous les `[X]` X11/jeux repassés à `[ ]`.

### Fin d'installation
```
reboot
```
**Retirer la clé Ventoy dès l'apparition du message de reboot**, pour démarrer
sur le disque interne fraîchement installé.

---

## 5. Post-installation — premiers réglages

### Connexion initiale
```bash
ssh zeta-secure
```
**Difficulté** — avertissement de sécurité SSH (nouvelle machine, même IP) :
```
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```
**Solution** :
```bash
ssh-keygen -f ~/.ssh/known_hosts -R '[IP_PC4]'
ssh zeta-secure   # accepter la nouvelle empreinte
```

### `doas` non configuré
**Difficulté** :
```
doas: doas is not enabled, /etc/doas.conf: No such file or directory
```
**Solution** — passer par `su` (mot de passe root) pour créer le fichier :
```bash
su
echo 'permit persist keepenv hprzeta' > /etc/doas.conf
exit
doas whoami   # doit répondre "root"
```

### Prompt personnalisé (ksh — cf. [[Guide-Linux-Commandes]] §6)
Restauré via l'archive de sauvegarde (voir §6), mais **non actif tant que
`~/.profile` n'est pas rechargé** dans la session courante :
```bash
. ~/.profile
```
> Sur une session déjà ouverte (console locale) qui ne prend pas le nouveau
> prompt même après `. ~/.profile` : se déconnecter et se reconnecter
> (`exit`/`logout` puis re-login) force la relecture complète du profil.

---

## 6. Sauvegarde et restauration de la config (ancien PC4 → nouveau)

### 6.1 — Bascule réseau (jamais les 2 machines simultanément)
Même IP (`[IP_PC4]`) sur les deux machines → **toujours débrancher l'une
avant de rebrancher l'autre**, jamais les deux sur le réseau en même temps
(conflit IP).

### 6.2 — Sauvegarde depuis l'ancien PC4 (rebranché temporairement)
```bash
ssh -t zeta-secure "doas tar czf /tmp/zeta-secure-backup.tgz \
  /etc/wireguard/ \
  /etc/hostname.wg0 \
  /etc/hostname.re0 \
  /etc/pf.conf \
  /etc/doas.conf \
  /etc/rc.local \
  /etc/resolv.conf \
  /home/<utilisateur>/.profile \
  /home/<utilisateur>/.ssh/ \
  /var/cron/tabs/hprzeta 2>/dev/null"

scp zeta-secure:/tmp/zeta-secure-backup.tgz ~/projet_zeta/docs/archive/
```
> Résultat : archive de 2,9 Ko seulement (taille faible normale — texte pur,
> pas de binaires).

### 6.3 — Transfert et extraction sur le nouveau portable
```bash
scp ~/projet_zeta/docs/archive/zeta-secure-backup.tgz zeta-secure:/tmp/
```
**Difficulté** — `doas tar xzf ...` échoue tant que `doas` n'est pas configuré
(voir §5) ; une fois `doas` opérationnel :
```bash
doas tar xzf /tmp/zeta-secure-backup.tgz -C /
```

### 6.4 — Installer `wireguard-tools` (absent d'une install fraîche)
```bash
doas pkg_add wireguard-tools
```

---

## 7. Restauration WireGuard — le bug le plus long à résoudre

### 7.1 — Symptôme
```bash
doas sh /etc/netstart wg0
# → ifconfig: wgaip: wgpeer not set
```

### 7.2 — Diagnostic
```bash
cat -n /etc/hostname.wg0
```
Fichier restauré (lignes 4 et 5) :
```
4  wgpeer [CLE_PUB_TEL]
5  wgaip [WG_TEL]/32
```
**Cause identifiée** : dans `/etc/hostname.<if>` sous OpenBSD, chaque ligne est
passée à `ifconfig` comme un **appel séparé**. `wgpeer` et son `wgaip` associé
doivent être sur la **même ligne** pour qu'`ifconfig` sache à quel peer
rattacher l'IP autorisée — séparés sur deux lignes, le contexte du peer est
perdu entre les deux invocations.

### 7.3 — Correction
Fusionner en une seule ligne (édition `vi`, voir aide-mémoire
[[Guide-Linux-Commandes]] §7) :
```
wgpeer [CLE_PUB_TEL] wgaip [WG_TEL]/32
```
**Piège rencontré en éditant** : ajout du texte collé directement après le `=`
sans espace (`...8yc=wgaip...`) → invalide. Toujours vérifier visuellement
qu'un espace sépare bien la clé et `wgaip`.

### 7.4 — Validation
```bash
doas sh /etc/netstart wg0
ifconfig wg0
doas wg show wg0
```
Résultat attendu — interface up, 2 peers reconnus :
```
interface: wg0
  public key: [CLE_PUB_PC4]
  listening port: 51820

peer: [CLE_PUB_TEL]
  allowed ips: [WG_TEL]/32

peer: [CLE_PUB_PC1]
  allowed ips: [WG_PC1]/32
```

> 🔑 **Note du 15/11/2026 (O8b).** La clé privée de PC4 (`/etc/wireguard/privatekey`) avait été
> **restaurée telle quelle depuis le Dell** par cette migration ; elle a été **remplacée le 15/11/2026**
> par une nouvelle clé, et la clé publique de PC4 a donc changé (PC1 et le téléphone mis à jour).
> Procédure : [[Guide-Linux-Commandes]] §5 (« rotation de la clé de PC4 »). Un tunnel du téléphone
> qui échoue après cette migration ou cette rotation : [[Diagnostic-WireGuard-Hotspot]] §10.

---

## 8. Restauration du pare-feu `pf`

```bash
doas pfctl -f /etc/pf.conf
doas pfctl -sr
```
Chargé sans erreur, règles identiques à l'ancien PC4 confirmées : NAT round-robin
sur `re0`, `block drop in all` par défaut, SSH (22), WireGuard (51820), ICMPv6
pour SLAAC, trafic `wg0` autorisé.

---

## 9. Recréation du DDNS (DuckDNS) — absent de la sauvegarde

**Constat** : `duck.sh` n'a été inclus dans aucune sauvegarde (absent du disque
restauré, absent de `find / -iname "duck.sh"`), et `crontab -l` vide.

### 9.1 — Récupération du token
Retrouvé via historique de conversation (session du 15/06, [[Diagnostic-WireGuard-Hotspot]]) :
```
Domaine : [DDNS_PC4]
Token   : <TOKEN>
```
> ⚠️ Token exposé en clair lors de cette restauration — à régénérer sur le
> dashboard DuckDNS par prudence après coup.

### 9.2 — Recréation du script
**Difficulté** : `mkdir -p /etc/duckdns` sans `doas` → `Permission denied`.
**Solution** :
```bash
doas mkdir -p /etc/duckdns
doas tee /etc/duckdns/duck.sh > /dev/null << 'EOF'
#!/bin/sh
IP6=$(ifconfig re0 | awk '/inet6/ && !/fe80/ && !/temporary/ {print $2; exit}')
ftp -o /var/log/duckdns.log "https://www.duckdns.org/update?domains=[DDNS_NOM]&token=<TOKEN>&ip=&ipv6=${IP6}"
EOF
doas chmod 700 /etc/duckdns/duck.sh
doas chown root:wheel /etc/duckdns/duck.sh
```

### 9.3 — Test manuel
```bash
doas /etc/duckdns/duck.sh
doas cat /var/log/duckdns.log   # → OK
```
> `ipv6=` envoyé vide (portable pas encore en IPv6 global — `inet6 autoconf`
> non configuré sur ce nouveau matériel, contrairement à l'ancien PC4).
> Non bloquant : le A record (IPv4) se met à jour correctement.

### 9.4 — Cron
```bash
doas crontab -e
```
Ajouter en fin de fichier :
```
*/5 * * * * /etc/duckdns/duck.sh
```
Vérification :
```bash
doas crontab -l
```

---

## 10. Clé SSH `id_acer` (accès sans mot de passe depuis PC1)

**Symptôme** : `zeta_monitor.py` demandait un mot de passe pour PC4 alors que
la clé était censée être restaurée.

### Tentative 1 — `ssh-copy-id` échoue
```bash
ssh-copy-id -i ~/.ssh/id_acer.pub hprzeta@[IP_PC4]
# → sh: cannot create .ssh/authorized_keys: Permission denied
```

### Diagnostic — permissions cassées après restauration `tar`
```bash
ssh zeta-secure "ls -la ~/.ssh/"
```
`authorized_keys`, `known_hosts` appartenaient à **root** (héritage de
l'extraction via `doas tar xzf ... -C /`), bloquant l'écriture par `hprzeta`.

### Correction
```bash
ssh zeta-secure
doas chown -R hprzeta:hprzeta ~/.ssh
doas chmod 700 ~/.ssh
doas chmod 600 ~/.ssh/authorized_keys
exit
```

### Nouvelle tentative — clé déjà présente
```bash
ssh-copy-id -i ~/.ssh/id_acer.pub hprzeta@[IP_PC4]
# → WARNING: All keys were skipped because they already exist on the remote system.
```
> La clé était bien dans l'archive restaurée — seul le problème de permissions
> empêchait son utilisation. Une fois corrigé, plus besoin de la réinstaller.

### Validation
```bash
ssh -i ~/.ssh/id_acer -o IdentitiesOnly=yes hprzeta@[IP_PC4] "hostname"
# → zeta-secure (sans mot de passe)
```

---

## 11. Bug `zeta_monitor.py` — faux négatif sur machine multi-cœur

**Symptôme** : PC4 affiché `[✗]` dans le dashboard malgré `rc=0` (connexion SSH
réussie).

**Cause identifiée** (par Claude Code, session outillée) : le Compaq CQ58 est
**dual-core**, tourne un noyau OpenBSD **MP** (multiprocesseur) qui affiche
`top` avec **une ligne par cœur** (`CPU0 states:`, `CPU1 states:`) au lieu
d'une seule ligne `CPU states:` comme sur l'ancien PC4 (Pentium 4 mono-cœur).
Le script cherchait le pattern exact `CPU states:` (sans chiffre) → sortie
vide sur cette machine → faux `[✗]` malgré une connexion parfaitement saine.

**Correction** dans `scripts/zeta_monitor.py` (`CMD_OPENBSD`) : nouveau pattern
`CPU[0-9]* states:` compatible mono- et multi-cœur, moyenne de l'idle calculée
sur tous les cœurs détectés.

**Vérification** :
```bash
python3 ~/projet_zeta/scripts/zeta_monitor.py
```
→ PC4 repasse `[✓]`, CPU/RAM affichés correctement.

---

## 12. Récapitulatif — état final

| Composant | État |
|---|---|
| OS | OpenBSD 7.9 (GENERIC.MP), installé neuf |
| Hostname | `zeta-secure` |
| IP | `[IP_PC4]` (identique à l'ancien PC4) |
| Interface | `re0` |
| User | `hprzeta`, `doas` configuré |
| Prompt | personnalisé (`ksh`, restauré) |
| WireGuard | `wg0` up, 2 peers (PC1, téléphone `zeta-vpn`) |
| Pare-feu `pf` | restauré, chargé sans erreur |
| DuckDNS | recréé, cron `*/5`, testé `OK` (A record ; AAAA non actif) |
| SSH sans mot de passe (PC1→PC4) | clé `id_acer`, permissions corrigées |
| `zeta_monitor.py` | corrigé pour support multi-cœur |
| Cluster | 4/4 machines `[✓]` |

**Non fait / à prévoir** :
- IPv6 global (`inet6 autoconf`) non configuré sur ce nouveau matériel →
  AAAA DuckDNS non actif, contournement 4G/CGNAT (cf.
  [[Diagnostic-WireGuard-Hotspot]]) potentiellement à refaire si besoin en
  déplacement
- Token DuckDNS exposé en clair pendant la restauration → à régénérer par
  prudence
- Ancien PC4 (Dell Dimension 4500) mis de côté, non réparé — cause du
  double-crash non confirmée avec certitude (hypothèse PSU)

---

## Voir aussi

- [[JOURNAL]] — entrée du 16/08/2026, diagnostic complet des 2 crashes
- [[Architecture-Cluster-Zeta]] — fiche machine à mettre à jour avec le nouveau matériel
- [[Guide-Linux-Commandes]] — commandes SSH/doas/OpenBSD/vi de référence
- [[Diagnostic-WireGuard-Hotspot]] — historique IPv6/DuckDNS, clés et secrets WireGuard
- [[Guide-Linux-Commandes]]

---
*Migration-PC4-Compaq-CQ58-20260816.md · wiki racine · branche master · hprzeta · MAJ 2026-11-22 (chemin absolu remplacé par ~/, D38) · 2026-11-15 (note §7 clé privée remplacée) · 2026-08-16 · 474 lignes · 8 décembre 2026 (chemins personnels remplacés)*
