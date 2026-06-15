> **Fichier :** Architecture-Cluster-Zeta.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-06-15

# 🖥️ Architecture Cluster Zêta — 3 machines en réseau local

> Réseau local domestique · 3 machines Ubuntu/Debian/Linux Lite
> Interconnexion SSH sans mot de passe · 1 Gbit/s · Rôles complémentaires
> **Statut : CLUSTER COMPLET ✅ — 13 juin 2026**

---

## 1. Vue d'ensemble

```
Réseau local [LAN]
                    │
        ┌───────────┼───────────┐
        │           │           │
   ┌────▼────┐ ┌────▼────┐ ┌───▼─────┐
   │  i7     │ │  HP     │ │  Acer   │
   │PORTABLE │ │ FIXE    │ │ FIXE    │
   │ CALCUL  │ │ CALCUL  │ │STOCKAGE │
   │principal│ │secondair│ │ backup  │
   └─────────┘ └─────────┘ └─────────┘
  [IP_PC1] [IP_LAN] [IP_PC3]
    riemann     emmabuntus    pjexosql
    zeta-lab    zeta-hp3647h       zeta-livermore8
    zeta-lab    zeta-hp       zeta-acer
       ✅           ✅            ✅
```

---

## 2. Fiche technique des 3 machines

### 🔵 Node 1 — Portable i7 (machine principale)

| Composant | Détail |
|-----------|--------|
| OS | Ubuntu 24.04 LTS |
| CPU | Intel Core i7-7500U · 2C/4T HT · 2.7–3.5 GHz |
| RAM | 8 Go DDR4 + 16 Go swap `/mnt/data` |
| GPU | NVIDIA GTX 960M · 4 Go VRAM · CUDA 12.2 |
| IP locale | **[IP_PC1]** ✅ |
| User | `riemann` |
| Hostname | `zeta-lab` |
| Alias SSH | `zeta-lab` (depuis les autres nodes) |
| Rôle | Calcul principal · orchestration · git · wiki |
| Pipeline | v12 · 8 workers · 8.8 min T=100k ✅ |

### 🟢 Node 2 — HP Compaq 8000 Elite (calcul secondaire)

| Composant | Détail |
|-----------|--------|
| Modèle | HP Compaq 8000 Elite |
| OS | Debian 6.1 (Bookworm) · kernel 6.1.158-1 amd64 |
| CPU | Intel Core 2 Quad Q9400 · **4C/4T** · 3.0 GHz · 2009 |
| RAM | DDR3 1333 MHz · jusqu'à **16 Go** (4 slots) |
| DD | SATA 80 Go + IDE 500 Go |
| Réseau | Intel 82567H-3 · **1 Gbit/s** filaire · `enp0s25` |
| IP locale | **[IP_LAN]** ✅ |
| User | `emmabuntus` |
| Hostname | `zeta-hp3647h` |
| Alias SSH | `zeta-hp` |
| Rôle | Calcul secondaire · 4 vrais cœurs FPU |
| Statut SSH | ✅ Connecté depuis i7 |

### 🟡 Node 3 — Acer Linux Lite (stockage/backup)

| Composant | Détail |
|-----------|--------|
| Modèle | Acer · Linux Lite 3.8 (base Ubuntu) |
| CPU | AMD Athlon II x2 215 · 2C · 2.7 GHz · 64 bit |
| RAM | 4 Go DDR2 (extensible 8 Go) |
| DD | 1 To Hitachi HDT72101 |
| Réseau | Marvell Yukon 88E8071 · **1 Gbit/s** filaire · `enp2s0` |
| IP locale | **[IP_PC3]** ✅ |
| User | `pjexosql` |
| Hostname | `zeta-livermore8` |
| Alias SSH | `zeta-acer` |
| Rôle | Stockage CSV · backup Proton Drive · monitoring |
| Statut SSH | ✅ Connecté depuis i7 |

---

## 3. Configuration SSH complète

### Clé SSH (générée sur i7 le 2026-06-13)

```bash
ssh-keygen -t ed25519 -C "hprzeta-zeta-cluster" -f ~/.ssh/zeta_cluster
# Clé publique :
# ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFxG2BALVzYBqNDbcCgBSYeeeC//EKe5Q9+tt2wqwk26 hprzeta-zeta-cluster
```

### Config `~/.ssh/config` sur i7 (opérationnelle)

```
Host zeta-acer
    HostName [IP_PC3]
    User pjexosql
    IdentityFile ~/.ssh/zeta_cluster

Host zeta-hp
    HostName [IP_LAN]
    User emmabuntus
    IdentityFile ~/.ssh/zeta_cluster
```

### Statut connexions SSH ✅

| Connexion | Commande | Statut |
|-----------|----------|--------|
| i7 → Acer | `ssh zeta-acer` | ✅ Opérationnel |
| i7 → HP | `ssh zeta-hp` | ✅ Opérationnel |

---

## 4. Procédure d'installation SSH (étapes + problèmes rencontrés)

### Sur chaque node (procédure standard)

```bash
# 1. Installer openssh-server
sudo apt update && sudo apt install -y openssh-server
sudo systemctl enable ssh && sudo systemctl start ssh

# 2. Autoriser la clé publique i7
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFxG2BALVzYBqNDbcCgBSYeeeC//EKe5Q9+tt2wqwk26 hprzeta-zeta-cluster" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

# 3. Vérifier l'IP
hostname -I
```

### Problèmes rencontrés sur le HP Debian — journal

#### Problème 1 : Lock dpkg
```
E: dpkg a été interrompu — sudo dpkg --configure -a nécessaire
Could not get lock /var/lib/dpkg/lock-frontend
```
**Cause** : MAJ interrompue, processus dpkg bloqué.
**Solution** :
```bash
sudo rm /var/lib/dpkg/lock-frontend
sudo rm /var/lib/dpkg/lock
sudo rm /var/cache/apt/archives/lock
sudo dpkg --configure -a
```

#### Problème 2 : debconf.dat locked
```
debconf: DbDriver "config": /var/cache/debconf/config.dat is locked
```
**Cause** : processus debconf zombie après interruption MAJ.
**Solution** :
```bash
sudo kill $(lsof /var/cache/debconf/config.dat 2>/dev/null | awk 'NR>1{print $2}')
sudo DEBIAN_FRONTEND=noninteractive dpkg --configure -a
```

#### Problème 3 : sshd_config manquant
```
/etc/ssh/sshd_config: No such file or directory
```
**Cause** : openssh-server installé mais post-install script échoué.
**Solution** :
```bash
sudo ssh-keygen -A   # Régénère les clés hôte
sudo bash -c 'echo "Port 22
PermitRootLogin no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
PasswordAuthentication yes" > /etc/ssh/sshd_config'
```

#### Problème 4 : Privilege separation user sshd manquant
```
Privilege separation user sshd does not exist
```
**Cause** : utilisateur système `sshd` absent (non créé par dpkg échoué).
**Solution** :
```bash
sudo useradd -r -s /usr/sbin/nologin -d /run/sshd sshd
sudo mkdir -p /run/sshd
sudo systemctl start ssh
```
✅ **SSH actif après cette étape.**

---

## 4b. Connexion bidirectionnelle — HP et Acer → i7

### Clés générées sur chaque node fixe

```bash
# Sur HP et sur Acer (même commande) :
ssh-keygen -t ed25519 -C "zeta-hp"   -f ~/.ssh/id_ed25519  # sur HP
ssh-keygen -t ed25519 -C "zeta-acer" -f ~/.ssh/id_ed25519  # sur Acer
# Enter 2 fois — pas de passphrase
```

### Clés publiques des nodes (à ajouter sur i7)

```bash
# Sur le i7 — autoriser HP et Acer à se connecter :
echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBD9slNvgHnVlcbEzgJV+guBcwVAM14XQnJhZOd7UnhN zeta-hp" >> ~/.ssh/authorized_keys
echo "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIE2UfOjfgkRGJAGxOLxAMdHumveEbXOn3uLMBKT8CrNO zeta-acer" >> ~/.ssh/authorized_keys
```

### Alias SSH `zeta-icor7` sur HP et Acer

```bash
# Sur HP ET sur Acer (même config) :
cat >> ~/.ssh/config << 'EOF'
Host zeta-icor7
    HostName [IP_PC1]
    User riemann
    IdentityFile ~/.ssh/id_ed25519
EOF
```

### Tableau complet des connexions SSH ✅

| De → Vers | Commande | Statut |
|-----------|----------|--------|
| i7 → Acer | `ssh zeta-acer` | ✅ |
| i7 → HP | `ssh zeta-hp` | ✅ |
| HP → i7 | `ssh zeta-icor7` | ✅ |
| Acer → i7 | `ssh zeta-icor7` | ✅ |
| HP → Acer | `ssh pjexosql@[IP_PC3]` | *(non configuré)* |
| Acer → HP | `ssh emmabuntus@[IP_LAN]` | *(non configuré)* |

> ⚠️ `zeta-icor7` est un alias SSH — toujours taper `ssh zeta-icor7`, pas juste `zeta-icor7`.

---

## 5. Commandes utiles depuis i7

### Connexion

```bash
ssh zeta-acer          # → pjexosql@zeta-livermore8
ssh zeta-hp            # → emmabuntus@zeta-hp3647h
exit                   # Quitter la session SSH
```

### Transfert de fichiers

```bash
# Envoyer code vers HP
scp ~/projet_zeta/src/calculs/optimisation/compute_zeros_v12.py \
    zeta-hp:~/projet_zeta/src/

# Récupérer résultats du HP
scp zeta-hp:~/projet_zeta/calculs/zeros_*.csv ~/projet_zeta/calculs/

# Backup calculs vers Acer
rsync -avz ~/projet_zeta/calculs/ zeta-acer:~/backup/calculs/
rsync -avz ~/projet_zeta/logs/    zeta-acer:~/backup/logs/
rsync -avz ~/projet_zeta/pdf/     zeta-acer:~/backup/pdf/
```

### Monitoring à distance

```bash
# Suivre un run sur le HP
ssh zeta-hp "tail -f ~/projet_zeta/logs/run_current.log"

# Charge CPU sur chaque node
ssh zeta-hp   "uptime && free -h"
ssh zeta-acer "uptime && df -h"

# Lancer un calcul sur le HP en arrière-plan
ssh zeta-hp "cd ~/projet_zeta && source zeta_env/bin/activate && \
  nohup python src/calculs/optimisation/compute_zeros_v12.py \
  2>&1 | tee logs/run_hp_\$(date +%Y%m%d_%H%M%S).log &"
```

---

## 6. Prochaines étapes — HP (installation calcul)

```bash
# Depuis i7 via SSH :
ssh zeta-hp

# Installer Python + libs calcul
sudo apt install -y python3 python3-pip python3-venv \
  libmpfr-dev libgmp-dev libflint-dev build-essential rsync

# Créer venv
mkdir -p ~/projet_zeta && cd ~/projet_zeta
python3 -m venv zeta_env
source zeta_env/bin/activate
pip install mpmath numpy

# Copier le code depuis i7 (depuis le i7) :
rsync -avz ~/projet_zeta/src/     zeta-hp:~/projet_zeta/src/
rsync -avz ~/projet_zeta/scripts/ zeta-hp:~/projet_zeta/scripts/
rsync -avz ~/projet_zeta/config/  zeta-hp:~/projet_zeta/config/
```

---

## 7. Prochaines étapes — Acer (backup)

```bash
# Installer rclone
curl https://rclone.org/install.sh | sudo bash

# Configurer Proton Drive
rclone config

# Cron backup quotidien à 2h
echo '0 2 * * * rclone copy ~/backup/ protondrive:hprzeta/Riemann_Lab/backup/ --include "*.csv" --include "*.pdf"' | crontab -
```

---

## 8. Pipeline distribué futur (v13 OS)

```
┌──────────────────────────────────────────────────────┐
│           Pipeline distribué T=1 000 000              │
├──────────────────────────────────────────────────────┤
│  i7 [IP_PC1] — orchestrateur                     │
│  ├── Segments [14, 500k]     → calcul local (8W)     │
│  └── Segments [500k, 1000k] → ssh zeta-hp (4W)      │
│                                                       │
│  HP [IP_LAN] — worker                            │
│  ├── 4 workers Illinois/Arb                          │
│  └── Résultats → rsync → zeta-acer                   │
│                                                       │
│  Acer [IP_PC3] — collecteur                      │
│  ├── Agrège les CSV des 2 nodes                      │
│  └── rclone → Proton Drive (backup auto)             │
│                                                       │
│  Total : 8W (i7) + 4W (HP) = 12 workers             │
│  T=100k : ~6 min · T=1M v12 : ~25h · T=1M OS : ~2h  │
└──────────────────────────────────────────────────────┘
```

---

## 9. Estimation gain cluster

| Config | Workers | T=100k | T=1M v12 | T=1M OS |
|--------|---------|--------|---------|--------|
| i7 seul | 8 HT | **8.8 min** ✅ | ~37–47 h | ~2–4 h |
| i7 + HP | 8+4=12 | ~6 min | ~25–30 h | ~1.5–2.5 h |
| + Acer stockage | — | — | — | — |

---

---

## 10. PC4 — zeta-secure (bastion VPN / pare-feu OpenBSD)

> Ajouté le 2026-06-15 — PC4 n'est pas un nœud de calcul mais le gardien du périmètre réseau.

| Composant | Détail |
|-----------|--------|
| Modèle | PC générique i386 |
| OS | OpenBSD 7.9 / i386 |
| CPU | x86 32 bits |
| IP locale | **[IP_PC4]** (`re0`) ✅ |
| IP VPN | **[WG_PC4]** (concentrateur WireGuard `wg0`) |
| Hostname | `zeta-secure` |
| DDNS | `[DDNS_PC4]` (AAAA mis à jour toutes les 5 min) |
| Rôle | Bastion VPN · pare-feu pf · point d'entrée externe |
| Statut | ✅ Opérationnel depuis 2026-06-15 |

---

## 11. Accès VPN externe — Architecture et chemin réseau

### Schéma — téléphone 4G → cluster via IPv6

```
                         Internet (4G)
                              │
                    [Téléphone Android]
                    WireGuard "zeta-vpn"
                    [WG_TEL]/32
                    Endpoint: [DDNS_PC4]:51820
                              │
                              │ IPv6 ([IPV6]/51820 UDP)
                              │
                    [Box SFR GR140IG]
                    Préfixe délégué /56 : [IPV6]/56
                    LAN : [IPV6]/64
                    Règle "Réseau v6" : UDP 51820 → PC4 activée
                              │
                    [PC4 — zeta-secure [IP_PC4]]
                    OpenBSD 7.9 · re0 (IPv6 SLAAC global)
                    WireGuard wg0 · [WG_PC4]/24
                    pf : block in / pass WireGuard + ICMPv6
                              │
                       ┌──────┴──────┐
                       │  LAN local  │  [LAN]
              ┌────────▼────┐   ┌────▼───────┐   ┌────▼───────┐
              │PC1 zeta-lab │   │PC2 zeta-hp │   │PC3 zeta-acer│
              │[IP_PC1] │   │[IP_LAN]│   │[IP_PC3] │
              │[WG_PC1]/24 │   │ (futur pair│   │ (futur pair │
              └─────────────┘   │  WireGuard)│   │  WireGuard) │
                                └────────────┘   └─────────────┘
```

### Adresse IPv6 de PC4

| Type | Adresse | Usage |
|------|---------|-------|
| Locale-lien | `fe80::240:f4ff:fecc:36a0` | Interne uniquement |
| Globale SLAAC | `[IPV6]` | Endpoint public ✅ |
| Temporary | (ignorée) | Ignorer pour un usage serveur |

> L'adresse globale SLAAC se renouvelle périodiquement (~12 min `pltime`, ~2 h `vltime`).
> `duck.sh` extrait en temps réel l'adresse non-temporary et met à jour le DDNS toutes les 5 min.

---

## 12. Peers WireGuard — table de référence (PC4 concentrateur)

| Pair | IP VPN | Clé publique (tronquée) | allowed-ips | Statut |
|------|--------|------------------------|-------------|--------|
| PC4 (serveur) | `[WG_PC4]/24` | — | — | ✅ concentrateur |
| PC1 zeta-lab | `[WG_PC1]/24` | `...` (i7) | `[RESEAU_WG]` | ✅ handshake OK |
| Téléphone Android | `[WG_TEL]/24` | `[CLE_PUB_TEL]` | `[RESEAU_WG], [LAN]` | ✅ testé 2026-06-15 |

> `allowed-ips` du téléphone inclut `[LAN]` pour accès complet au LAN via le tunnel.
> Test ping LAN depuis téléphone → reporté à la prochaine session.

### Extrait configuration `/etc/wireguard/wg0.conf` (PC4, OpenBSD)

```ini
[Interface]
Address = [WG_PC4]/24
ListenPort = 51820
PrivateKey = <clé privée PC4>

[Peer]
# PC1 — zeta-lab (i7)
PublicKey = <clé publique PC1>
AllowedIPs = [WG_PC1]/32

[Peer]
# Téléphone Android
PublicKey = [CLE_PUB_TEL]
AllowedIPs = [WG_TEL]/32
```

---

## 13. Configuration pf (PC4) — règles critiques IPv6

```pf
# Variables
ext_if = "re0"

# Politique par défaut
block in all
pass out all

# WireGuard — entrant IPv4 et IPv6
pass in on $ext_if proto udp from any to any port 51820
pass in on wg0 all

# ICMPv6 — INDISPENSABLE pour SLAAC (RA, NDP)
pass in on $ext_if inet6 proto icmp6 icmp6-type {routeradv, neighbradv, neighbrsol, redir}
pass out on $ext_if inet6 proto icmp6 all
```

> ⚠️ **Sans la règle `icmp6-type {routeradv,...}`**, `inet6 autoconf` dans `/etc/hostname.re0`
> reste sans effet : les Router Advertisements sont bloqués avant que la pile TCP/IP les traite.
> Le type correct sous OpenBSD est `neighbrsol` (pas `neighbrsolicit`).

### `/etc/hostname.re0` — ligne ajoutée

```
inet6 autoconf
```

---

## 14. DuckDNS — `duck.sh` (mise à jour AAAA automatique)

```sh
#!/bin/sh
# Extraire l'adresse IPv6 globale non-temporary de re0
IP6=$(ifconfig re0 | awk '/inet6/ && !/fe80/ && !/temporary/ {print $2; exit}')
TOKEN="<token_duckdns>"
DOMAIN="[DDNS_NOM]"

# Pousser A (IPv4 vide si CGNAT) et AAAA
curl -s "https://www.duckdns.org/update?domains=${DOMAIN}&token=${TOKEN}&ip=&ipv6=${IP6}" >> /var/log/duck.log 2>&1
```

Cron : `*/5 * * * * /etc/duckdns/duck.sh` — vérifié avec `crontab -l`.

---

## 15. Leçons apprises — IPv6, pf, box SFR, WireGuard

| Piège | Symptôme | Solution |
|-------|----------|----------|
| CGNAT IPv4 | `curl ifconfig.me` renvoie une IP "publique" mais la box en affiche une RFC1918 | Comparer avec l'IP WAN dans l'interface box, pas depuis l'intérieur du réseau |
| Pare-feu IPv6 box SFR distinct du NAT | Règle UDP 51820 en NAT/redirection créée, mais trafic IPv6 entrant quand même bloqué | Ouvrir la section "Réseau v6 → Sécurité → Accès" de l'interface box |
| SLAAC OpenBSD bloqué par pf | `inet6 autoconf` dans `/etc/hostname.re0` mais aucune adresse globale | Ajouter `pass in ... icmp6-type {routeradv,...}` dans `pf.conf` |
| `rx=0` persistant WireGuard Android | Le paquet part (tx croissant) mais n'arrive jamais | Chercher du côté des pare-feu intermédiaires (box), pas du client |
| Adresse SLAAC temporary | DDNS pointe sur une adresse qui change toutes les quelques minutes | Filtrer avec `awk '!/temporary/'` dans `duck.sh` |

---

## Voir aussi

- [[Plancher-Hardware-Architecture]] — limites hardware, mur de latence
- [[Etape-1-Calcul-des-zéros-non-triviaux]] — pipeline v12
- [[STACK]] — roadmap, outils, matériel
- [[JOURNAL]] — entrée 2026-06-15 : session configuration VPN PC4

---

*Architecture-Cluster-Zeta.md · wiki racine · branche master · hprzeta · MAJ 2026-06-15 · 526 lignes*
