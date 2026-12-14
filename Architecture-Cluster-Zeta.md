> **Fichier :** Architecture-Cluster-Zeta.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-12-14 (matériel PC1, PC2, PC4, PC5 relevé ; système de PC3 corrigé ; CUDA de PC1, réseau et services de PC3) ; 2026-08-30 (accès distant : rebond pur bastion §1 — voir [[Diagnostic-WireGuard-Hotspot]] §8 ; session réseau 23/08 — IP fixe PC2/PC3, nettoyage PC4, correction adresse IPv6 §11, §15)

# 🖥️ Architecture Cluster Zêta — 5 machines en réseau local

> Réseau local domestique · 5 machines Ubuntu/Debian/OpenBSD
> Interconnexion SSH sans mot de passe · PC4 = bastion WireGuard accès externe IPv6
> **Statut : MONITOR 5/5 ✅ + TMUX CLUSTER ✅ + ACCÈS DISTANT PC1 VALIDÉ ✅ — 23 juin 2026 (PC5 ajouté 20/09/2026)**
> ⚠️ Adresses IP/hostname DDNS retirés de ce document (purge identifiants réseau) — détail complet dans la doc interne (skills privés), non reproduit ici.

---

## 1. Vue d'ensemble

```
Internet (4G / WiFi externe)
      │
      ▼ UDP 51820 IPv6 — DDNS dédié (non divulgué)
┌───────────────────────────────────────┐
│  PC4 — zeta-secure (IP LAN interne)  │
│  OpenBSD 7.9 amd64 — Bastion VPN     │
│  WireGuard wg0 — concentrateur VPN   │
└──────────────┬────────────────────────┘
               │ réseau LAN privé
               │ + réseau VPN privé
   ┌───────────┼───────────────┬──────────────────┬──────────────┐
   │           │               │                  │              │
 PC1          PC2            PC3             [box SFR]         PC5
zeta-lab   zeta-calc-     zeta-backup        CGNAT IPv4      zeta-monitor
Ubuntu i7  second Debian  Ubuntu 16.04 i686  (WAN masqué)    Debian 12
Orchestr.  Core2Duo       backup+log                          Monitoring
client VPN                (log pending)                     (via bastion)

Téléphone (client VPN)   ──WireGuard──▶ PC4 bastion (concentrateur) ──ProxyJump──▶ PC2/PC3/PC5
PC1 distant (client VPN) ──WireGuard──▶ PC4 bastion (concentrateur) ──ProxyJump──▶ PC2/PC3/PC5
```

> **MAJ 30/08/2026** — le tunnel ne route que le réseau VPN privé (rebond pur
> par le bastion, cf. [[Diagnostic-WireGuard-Hotspot]] §8) : PC2/PC3 sont
> atteints par `ProxyJump` SSH via PC4, jamais par une route LAN injectée dans
> le tunnel.

---

## 2. Fiche technique PC1 à PC3

### 🔵 Node 1 — Portable i7 (machine principale)

| Composant | Détail |
|-----------|--------|
| OS | Ubuntu 24.04 LTS |
| CPU | Intel Core i7-7500U · 2C/4T HT · 2.7–3.5 GHz |
| RAM | 16 Go DDR4 (15 Gio visibles) + 16 Go swap `/mnt/data` |
| DD | HDD SATA 1 To |
| GPU | NVIDIA GTX 960M · 4 Go VRAM · CUDA : `nvcc` 12.0, CuPy 12.9, pilote jusqu'à 13.0 |
| IP locale | *(interne, non divulguée)* ✅ |
| User | `riemann` |
| Hostname | `zeta-lab` |
| Alias SSH | `zeta-lab` (depuis les autres nodes) |
| Rôle | Calcul principal · orchestration · git · wiki |
| Pipeline | v12 · 8 workers · 9.2 min T=100k ✅ |

### 🟢 Node 2 — HP Compaq 8000 Elite (calcul secondaire)

| Composant | Détail |
|-----------|--------|
| Modèle | HP Compaq 8000 Elite · carte mère HP 3647h |
| OS | Debian 12 (Bookworm) · kernel 6.1 amd64 |
| CPU | Intel Core2Duo E8400 · **2C/2T** · 3.0 GHz · 64 bits |
| RAM | 8 Go DDR3 1333 MHz (4 × 2 Go) · jusqu'à **16 Go** (4 slots) |
| DD | SATA 80 Go + SATA 500 Go |
| Réseau | Intel 82567LM-3 · **1 Gbit/s** filaire · `enp0s25` |
| IP locale | *(interne, non divulguée)* ✅ |
| Méthode IP | Fixe — NetworkManager `manual` (connexion `zeta-calc-second-LAN2`), depuis 23/08/2026 |
| DNS | résolveurs du FAI (harmonisés 23/08/2026) |
| User | `hprzeta` |
| Hostname | `zeta-calc-second` |
| Alias SSH | `zeta-calc-second` |
| Rôle | Calcul secondaire · Gigabit ethernet stable |
| Statut SSH | ✅ Connecté depuis PC1 |

### 🟡 Node 3 — Acer Aspire M3203 (backup)

| Composant | Détail |
|-----------|--------|
| Modèle | Acer Aspire M3203 · carte mère RS780HVF (DMI, mesuré le 11/11/2026 ; l'ancienne mention « Compaq Presario SG3210FR / ECS Livermore8 » était celle de `pcfix2`, un autre PC) |
| OS | Linux Lite 3.8 (base Ubuntu 16.04.7 LTS) — kernel 4.4.0-210 i686 32-bit (mesuré le 11/11/2026) |
| CPU | AMD Athlon II X2 215 · 2C · 2.7 GHz · 64 bits |
| RAM | 6 Go DDR2 667 MHz (2 × 2 Go + 2 × 1 Go, 4 slots pleins, capacité max 8 Go) — 5,7 Go visibles, mesuré le 11/11/2026 |
| DD | 250 Go Hitachi |
| Réseau | Marvell 88E8071 · **1 Gbit/s** · `enp2s0` |
| IP locale | *(interne, non divulguée)* ✅ |
| Méthode IP | Fixe — NetworkManager `manual` (connexion `zeta-backup-LAN3`), depuis 23/08/2026 |
| DNS | résolveurs du FAI (harmonisés 23/08/2026) |
| User | `hprzeta` |
| Hostname | `zeta-backup` |
| Alias SSH | `zeta-backup` |
| Rôle | Backup nocturne (rsync+rclone) · monitor cluster |
| Statut SSH | ✅ Connecté depuis PC1 |
| Python | **3.5.2** (Ubuntu 16.04 LTS) — f-strings interdits, `.format()` obligatoire |
| Monitor | ✅ `zeta_monitor.py` opérationnel (PYTHONNOUSERSITE=1 dans CMD_LINUX) |

---

## 3. Configuration SSH complète

### Clé SSH (générée sur i7 le 2026-06-13)

```bash
ssh-keygen -t ed25519 -C "hprzeta-zeta-cluster" -f <clé SSH dédiée>
# Clé publique (non secrète, empreinte omise ici) :
# ssh-ed25519 AAAA...(tronquée) hprzeta-zeta-cluster
```

### Config `~/.ssh/config` sur PC1 (opérationnelle)

```
Host zeta-calc-second
    HostName <IP interne — non divulguée>
    User hprzeta
    IdentityFile <clé SSH dédiée>

Host zeta-backup
    HostName <IP interne — non divulguée>
    User hprzeta
    IdentityFile <clé SSH dédiée>

Host zeta-secure
    HostName <IP interne — non divulguée>
    User hprzeta
    IdentityFile <clé SSH dédiée>
```

### Statut connexions SSH ✅

| Connexion | Commande | Statut |
|-----------|----------|--------|
| PC1 → PC2 | `ssh zeta-calc-second` | ✅ Opérationnel |
| PC1 → PC3 | `ssh zeta-backup` | ✅ Opérationnel |
| PC1 → PC4 | `ssh zeta-secure` | ✅ Opérationnel |

---

## 4. Procédure d'installation SSH (étapes + problèmes rencontrés)

### Sur chaque node (procédure standard)

```bash
# 1. Installer openssh-server
sudo apt update && sudo apt install -y openssh-server
sudo systemctl enable ssh && sudo systemctl start ssh

# 2. Autoriser la clé publique i7
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "ssh-ed25519 AAAA...(tronquée) hprzeta-zeta-cluster" >> ~/.ssh/authorized_keys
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

> **Provisoire :** passer à `PasswordAuthentication no` une fois la clé publique installée et testée.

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

## 4b. Connexion bidirectionnelle — PC2/PC3 → PC1 (zeta-lab)

### Clés générées sur chaque node fixe

```bash
# Sur PC2 et sur PC3 (même commande) :
ssh-keygen -t ed25519 -C "zeta-calc-second" -f <clé SSH dédiée>  # sur PC2
ssh-keygen -t ed25519 -C "zeta-backup"      -f <clé SSH dédiée>  # sur PC3
# Enter 2 fois — pas de passphrase
```

### Clés publiques des nodes (à ajouter sur PC1)

```bash
# Sur PC1 — autoriser PC2 et PC3 à se connecter :
echo "ssh-ed25519 AAAA...(tronquée) zeta-calc-second" >> ~/.ssh/authorized_keys
echo "ssh-ed25519 AAAA...(tronquée) zeta-backup" >> ~/.ssh/authorized_keys
```

### Alias SSH `zeta-lab` sur PC2 et PC3

```bash
# Sur PC2 ET sur PC3 (même config) :
cat >> ~/.ssh/config << 'EOF'
Host zeta-lab
    HostName <IP interne — non divulguée>
    User riemann
    IdentityFile <clé SSH dédiée>
EOF
```

### Tableau complet des connexions SSH ✅

| De → Vers | Commande | Statut |
|-----------|----------|--------|
| PC1 → PC2 | `ssh zeta-calc-second` | ✅ |
| PC1 → PC3 | `ssh zeta-backup` | ✅ |
| PC1 → PC4 | `ssh zeta-secure` | ✅ |
| PC1 → PC5 | `ssh zeta-monitor` | ✅ |
| PC2 → PC1 | `ssh zeta-lab` | ✅ |
| PC3 → PC1 | `ssh zeta-lab` | ✅ |
| PC2 → PC3 | `ssh hprzeta@zeta-backup` | *(non configuré)* |
| PC3 → PC2 | `ssh hprzeta@zeta-calc-second` | *(non configuré)* |

---

## 5. Commandes utiles depuis PC1 (zeta-lab)

### Connexion

```bash
ssh zeta-calc-second   # → hprzeta@zeta-calc-second (PC2)
ssh zeta-backup        # → hprzeta@zeta-backup (PC3)
ssh zeta-secure        # → hprzeta@zeta-secure (PC4 OpenBSD)
exit                   # Quitter la session SSH
```

### Transfert de fichiers

```bash
# Envoyer code vers PC2
scp ~/projet_zeta/src/calculs/optimisation/compute_zeros_v12.py \
    zeta-calc-second:~/projet_zeta/src/

# Récupérer résultats de PC2
scp zeta-calc-second:~/projet_zeta/calculs/zeros_*.csv ~/projet_zeta/calculs/

# Backup calculs vers PC3 (zeta-backup)
rsync -avz ~/projet_zeta/calculs/ zeta-backup:~/backup/calculs/
rsync -avz ~/projet_zeta/logs/    zeta-backup:~/backup/logs/
rsync -avz ~/projet_zeta/pdf/     zeta-backup:~/backup/pdf/
```

### Monitoring à distance

```bash
# Suivre un run sur PC2
ssh zeta-calc-second "tail -f ~/projet_zeta/logs/run_current.log"

# Charge CPU sur chaque node
ssh zeta-calc-second "uptime && free -h"
ssh zeta-backup      "uptime && df -h"

# Lancer un calcul sur PC2 en arrière-plan
ssh zeta-calc-second "cd ~/projet_zeta && source zeta_env/bin/activate && \
  nohup python src/calculs/optimisation/compute_zeros_v12.py \
  2>&1 | tee logs/run_pc2_\$(date +%Y%m%d_%H%M%S).log &"
```

---

## 6. Prochaines étapes — PC2 zeta-calc-second (installation calcul)

```bash
# Depuis PC1 via SSH :
ssh zeta-calc-second

# Installer Python + libs calcul
sudo apt install -y python3 python3-pip python3-venv \
  libmpfr-dev libgmp-dev libflint-dev build-essential rsync

# Créer venv
mkdir -p ~/projet_zeta && cd ~/projet_zeta
python3 -m venv zeta_env
source zeta_env/bin/activate
pip install mpmath numpy

# Copier le code depuis PC1 :
rsync -avz ~/projet_zeta/src/     zeta-calc-second:~/projet_zeta/src/
rsync -avz ~/projet_zeta/scripts/ zeta-calc-second:~/projet_zeta/scripts/
rsync -avz ~/projet_zeta/config/  zeta-calc-second:~/projet_zeta/config/
```

---

## 7. Prochaines étapes — PC3 zeta-backup (log-dns-moni)

```bash
# Services déjà déployés sur zeta-backup (session 15/06) :
# chrony (NTP), rsyslog, zeta_monitor.sh — dnsmasq (.lan) inactif au 14/12/2026

# Installer rclone (si pas encore fait)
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
│  zeta-lab — orchestrateur                             │
│  ├── Segments [14, 500k]     → calcul local (8W)     │
│  └── Segments [500k, 1000k] → ssh zeta-calc-second   │
│                                                       │
│  zeta-calc-second — worker                            │
│  ├── 2 workers Illinois/Arb                          │
│  └── Résultats → rsync → zeta-backup                 │
│                                                       │
│  zeta-backup — collecteur                             │
│  ├── Agrège les CSV des 2 nodes                      │
│  └── rclone → Proton Drive (backup auto)             │
│                                                       │
│  Total : 8W (zeta-lab) + 2W (zeta-calc-second)       │
│  T=100k : ~7 min · T=1M v12 : ~30h · T=1M OS : ~3h  │
└──────────────────────────────────────────────────────┘
```

---

## 9. Estimation gain cluster

| Config | Workers | T=100k | T=1M v12 | T=1M OS |
|--------|---------|--------|---------|--------|
| zeta-lab seul | 8 HT | **9.2 min** ✅ | ~37–47 h | ~2–4 h |
| zeta-lab + zeta-calc-second | 8+2=10 | ~7 min | ~30–35 h | ~2–3 h |
| + zeta-backup stockage | — | — | — | — |

---

---

## 10. PC4 — zeta-secure (bastion VPN / pare-feu OpenBSD)

> Ajouté le 2026-06-15 — PC4 n'est pas un nœud de calcul mais le gardien du périmètre réseau.
> **Migration matérielle le 2026-08-16** (Dell Dimension 4500 → Compaq CQ58, suite à 2 crashes
> matériels isolés le même jour) — détail complet : [[Migration-PC4-Compaq-CQ58-20260816]].

| Composant | Détail |
|-----------|--------|
| Modèle | Compaq CQ58 Notebook PC · amd64 |
| OS | OpenBSD 7.9 / amd64 |
| CPU | Intel Celeron B830 @1.80GHz · dual-core · 64 bits |
| RAM | 4 GB |
| Disque | HDD Hitachi 750 Go (698 Gio, `sd0`) |
| IP locale | *(interne, non divulguée)* (`re0`) ✅ |
| IP VPN | *(non divulguée)* (concentrateur WireGuard `wg0`) |
| User | `hprzeta` |
| Hostname | `zeta-secure` |
| Alias SSH | `zeta-secure` |
| DDNS | dédié, non divulgué ici (AAAA mis à jour toutes les 5 min) |
| Rôle | Bastion VPN · pare-feu pf · point d'entrée externe |
| Statut | ✅ Opérationnel depuis 2026-08-16 (nouveau matériel) |
| IPv6 temporaires | Désactivées (`inet6 autoconf -temporary` dans `/etc/hostname.re0`), 23/08/2026 |
| Résolution DNS | `resolvd` désactivé, DNS statique (résolveurs du FAI, 23/08/2026) |

---

## 11. Accès VPN externe — Architecture et chemin réseau

### Schéma — téléphone 4G → cluster via IPv6

```
                         Internet (4G)
                              │
                    [Téléphone Android]
                    WireGuard "zeta-vpn"
                    (client VPN)
                    Endpoint: DDNS dédié (non divulgué) :51820
                              │
                              │ IPv6 (adresse publique bastion, non divulguée)
                              │
                    [Box SFR — modèle non divulgué]
                    Préfixe IPv6 délégué (non divulgué)
                    Règle "Réseau v6" : UDP 51820 → PC4 activée
                              │
                    [PC4 — zeta-secure (IP LAN interne)]
                    OpenBSD 7.9 · re0 (IPv6 SLAAC global)
                    WireGuard wg0 — concentrateur VPN
                    pf : block in / pass WireGuard + ICMPv6
                              │
                       ┌──────┴──────┐
                       │  LAN local  │  (réseau privé, non divulgué)
              ┌────────▼────┐   ┌────────────────────┐   ┌────▼───────────┐
              │PC1 zeta-lab │   │PC2 zeta-calc-second│   │PC3 zeta-backup │
              │(IP interne) │   │(IP interne)        │   │(IP interne)    │
              │client VPN   │   │ (futur pair        │   │ (futur pair    │
              └─────────────┘   │  WireGuard)        │   │  WireGuard)    │
                                └────────────────────┘   └────────────────┘
```

### Adresse IPv6 de PC4

| Type | Adresse | Usage |
|------|---------|-------|
| Locale-lien | *(non divulguée)* | Interne uniquement |
| Globale SLAAC | *(non divulguée)* | Endpoint public ✅ (courante, corrigée 23/08/2026) |
| Temporary | Désactivées depuis 23/08/2026 (`inet6 autoconf -temporary`) | — |

> ⚠️ **Correction 23/08/2026** — cette section affichait une adresse périmée,
> obsolète depuis la migration matérielle du 16/08/2026.
> Toujours vérifier la valeur courante avec `dig +short AAAA <DDNS du bastion>`
> avant de s'y fier — voir [[Diagnostic-WireGuard-Hotspot]] pour le mode de
> défaillance associé (règle box qui ne suit pas ce changement automatiquement).
>
> L'adresse globale SLAAC se renouvelle périodiquement (`pltime`/`vltime` mesurés
> à ≈460 s le 23/08/2026 — remplace l'estimation précédente de ~12 min/~2 h, qui
> n'était pas mesurée). `duck.sh` extrait en temps réel l'adresse non-temporary et
> met à jour le DDNS toutes les 5 min.

---

## 12. Peers WireGuard — table de référence (PC4 concentrateur)

| Pair | IP VPN | Clé publique (tronquée) | allowed-ips | Statut |
|------|--------|------------------------|-------------|--------|
| PC4 (serveur) | *(non divulguée)* | — | — | ✅ concentrateur |
| PC1 zeta-lab | *(non divulguée)* | `...` (i7) | *(réseau VPN privé)* | ✅ handshake OK |
| Téléphone Android | *(non divulguée)* | `[CLE_PUB_TEL]` | *(réseau VPN privé + LAN)* | ✅ testé 2026-06-15 |

> `allowed-ips` du téléphone inclut le réseau LAN privé pour accès complet via le tunnel.
> Test ping LAN depuis téléphone → reporté à la prochaine session.

### Extrait configuration `/etc/wireguard/wg0.conf` (PC4, OpenBSD)

```ini
[Interface]
Address = <IP VPN concentrateur>/24
ListenPort = 51820
PrivateKey = <clé privée PC4>

[Peer]
# PC1 — zeta-lab (i7)
PublicKey = <clé publique PC1>
AllowedIPs = <IP VPN PC1>/32

[Peer]
# Téléphone Android
PublicKey = [CLE_PUB_TEL]
AllowedIPs = <IP VPN téléphone>/32
```

### Correction PC1 — accès distant validé (2026-06-23)

> Config PC1 créée le 14/06 mais jamais testée hors LAN : deux erreurs bloquaient
> l'accès complet au cluster depuis l'extérieur (ex. Paris/Free, hors du LAN SFR de PC4).

| Champ `wg0.conf` (PC1) | Avant (cassé) | Après (corrigé) |
|---|---|---|
| `Endpoint` | IP LAN (injoignable hors réseau SFR) | DDNS dédié du bastion |
| `AllowedIPs` | route uniquement PC4 | réseau VPN privé + LAN (route tout le LAN via le tunnel) |

```bash
# Correctifs appliqués sur PC1
sudo cp /etc/wireguard/wg0.conf /etc/wireguard/wg0.conf.bak
sudo sed -i 's|Endpoint = <IP LAN PC4>:51820|Endpoint = <DDNS bastion>:51820|' /etc/wireguard/wg0.conf
sudo sed -i 's|AllowedIPs = <IP VPN PC4>/32|AllowedIPs = <réseau VPN privé>, <réseau LAN privé>|' /etc/wireguard/wg0.conf
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0   # persistance au démarrage
```

**Validation depuis PC1, hors LAN SFR (Paris/Free, 2026-06-23) :**

| Cible | Résultat |
|---|---|
| `ping <IP VPN PC4>` (PC4 tunnel) | ✅ 0 % perte, 13 ms |
| `ping <IP LAN PC2>` (PC2 via PC4) | ✅ 0 % perte, 11 ms |
| `ping <IP LAN PC3>` (PC3 via PC4) | ✅ 0 % perte, 15 ms |
| `ssh -i <clé SSH dédiée> hprzeta@zeta-calc-second` | ✅ connexion OK |

> Le routage IPv4 LAN via le tunnel (point resté « reporté » pour le téléphone, voir
> tableau ci-dessus) fonctionnait déjà côté PC4 (`net.inet.ip.forwarding` actif) —
> aucune modification nécessaire côté PC4 pour ce test.
> PC1 est donc maintenant un client WireGuard pleinement opérationnel, accessible
> à distance (4G, autre box) avec accès complet au LAN privé.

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
DOMAIN="<sous-domaine DuckDNS — non divulgué>"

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
| Rebond du bridge LAN (box) | Sauvegarder la section *Service DHCP* de la box coupe les ports filaires ~3 s | Ne jamais le faire pendant un calcul, un job MPI ou un `rsync` ; le Wi-Fi (PC1) n'est pas affecté |
| `nmcli con reload` ≠ `con up` | Un profil NetworkManager modifié (ou son fichier) ne s'applique pas tout seul | `sudo nmcli con up <nom>` — sur une connexion déjà active, recharge sans couper le lien |
| Traduction automatique du navigateur | Sur l'interface box traduite en FR, chaque `zeta` saisi devenait `zêta` (accent invalide en nom d'hôte) | Basculer l'interface box en `EN` et désactiver la traduction de page avant toute saisie sur une interface d'administration |
| Colonne « Hôte » de `LAN → Équipements` | Affiche « Pas de nom » pour PC2/PC4 en IP fixe | Structurel : alimentée par l'option DHCP 12, qu'une machine en IP fixe n'envoie jamais — pas un réglage manquant |

---

## 16. Procédure de connexion au cluster (depuis PC1)

### Prérequis
- Lancer tmux session `zeta` : `tmux new -s zeta` ou `tmux attach -t zeta`
- Les alias SSH sont définis dans `~/.ssh/config` sur PC1

### Connexions directes (LAN)

```bash
ssh zeta-calc-second   # → hprzeta@zeta-calc-second (PC2 Debian)
ssh zeta-backup        # → hprzeta@zeta-backup (PC3 Ubuntu 16.04.7 i686)
ssh zeta-secure        # → hprzeta@zeta-secure (PC4 OpenBSD)
ssh zeta-monitor       # → hprzeta@zeta-monitor (PC5 Debian, via bastion)
```

> ⚠️ PC4 OpenBSD : si sudo nécessite un TTY interactif, utiliser `ssh -t zeta-secure doas commande`

### Connexion depuis l'extérieur (VPN WireGuard actif)

```bash
# 1. Activer WireGuard sur le device mobile/distant
#    Endpoint : DDNS dédié du bastion :51820 (IPv6 AAAA, non divulgué ici)
# 2. Depuis le device, accès direct au LAN :
ssh riemann@zeta-lab          # PC1 zeta-lab
ssh hprzeta@zeta-calc-second  # PC2 zeta-calc-second
ssh hprzeta@zeta-backup       # PC3 zeta-backup
ssh hprzeta@zeta-monitor      # PC5 zeta-monitor (via ProxyJump PC4)
```

### Couleurs tmux par machine

Les scripts SSH changent la couleur de la barre tmux pour identifier visuellement la machine :
- **Cyan/vert clair** → PC1 zeta-lab (Ubuntu, machine principale)
- **Jaune/orange** → PC2 zeta-calc-second (Debian)
- **Cyan clair** → PC3 zeta-backup (Ubuntu 16.04.7 i686)
- **Noir** → PC4 zeta-secure (OpenBSD — sobre, bastion)
- **Bleu** → PC5 zeta-monitor (Debian, monitoring — cyan déjà pris par PC3)

Exemple de wrapper SSH avec changement de couleur :

```bash
# Changer couleur barre tmux à la connexion
tmux set-option -g status-bg colour214   # jaune → PC2
ssh hprzeta@zeta-calc-second
tmux set-option -g status-bg colour28    # restaurer vert foncé par défaut
```

### Scripts pré-run obligatoires (PC1)

```bash
# Avant tout run de calcul zéros :
bash ~/projet_zeta/scripts/zeta_turbo_on.sh

# Lancer le run (exemple) :
cd ~/projet_zeta
nohup python src/calculs/optimisation/compute_zeros_v12.py ... &

# Après le run :
bash ~/projet_zeta/scripts/zeta_turbo_off.sh
```

---

## 17. Monitoring cluster — zeta_monitor.py + zeta_tmux.sh

> Ajouté le 2026-06-16 — monitor 4/4 opérationnel, session tmux colorée opérationnelle.
> **MAJ 20/09/2026** — PC5 `zeta-monitor` ajouté au dashboard, monitor 5/5 (voir [§18 PC5 — zeta-monitor](#18-pc5--zeta-monitor-nœud-monitoring)).

### zeta_monitor.py — état global 5/5

Script Python sur PC1 (`scripts/zeta_monitor.py`) qui interroge les 5 machines en parallèle via SSH (PC5 via `ProxyJump` sur le bastion, comme PC2/PC3).

| Machine | OS | Méthode CPU | Fix appliqué | Statut |
|---|---|---|---|---|
| PC1 `zeta-lab` | Ubuntu 24.04 | `/proc/stat` natif | — | ✅ |
| PC2 `zeta-calc-second` | Debian 12 | `/proc/stat` natif | — | ✅ |
| PC3 `zeta-backup` | Ubuntu 16.04.7 (Python 3.5.2) | `/proc/stat` via `top` batch | `PYTHONNOUSERSITE=1` + `.format()` | ✅ |
| PC4 `zeta-secure` | OpenBSD 7.9 amd64 | `top -b -n 1` (awk NF-1) | `len(p) >= 5`, idle=`p[-1]` | ✅ |
| PC5 `zeta-monitor` | Debian 12 | `/proc/stat` natif | — | ✅ (ajouté 20/09/2026) |

**Fixes appliqués dans `zeta_monitor.py` (session 2026-06-16) :**
- PC3 : f-strings remplacés par `.format()` (Python 3.5 ne supporte pas f-strings)
- PC3 : `PYTHONNOUSERSITE=1` préfixé dans `CMD_LINUX` (contourne `distutils-precedence.pth`)
- PC4 : CPU extrait via `top -b -n 1` (pas `/proc/stat` — absent sous OpenBSD)
- PC4 : `len(p) >= 5` au lieu de `>= 7` (OpenBSD top produit moins de colonnes)

```python
# Extrait zeta_monitor.py — commande SSH pour PC3 (Python 3.5)
CMD_LINUX = "PYTHONNOUSERSITE=1 python3 /home/<utilisateur>/proj/monitor_agent.py"

# Extrait — parsing CPU OpenBSD (top -b -n 1)
# Ligne : "CPU:  2.3% user, ... 96.2% idle"
p = line.split()
if len(p) >= 5 and p[0] == 'CPU:':
    idle = float(p[-1].replace('%', ''))
    cpu  = 100.0 - idle
```

### Couleurs curses du dashboard (labels machine)

> ⚠️ Système **distinct** des « Couleurs tmux par machine » ci-dessus (celles-là
> colorent le fond des panneaux `zeta_tmux.sh`, pas les labels du dashboard curses).

Le dict `MACHINES` de `scripts/zeta_monitor.py` fixe, par machine, la couleur du texte
`curses` utilisée pour le label (`PC1 · zeta-lab`, etc.) affiché dans le TUI :

| Machine | Couleur curses |
|---|---|
| PC1 `zeta-lab` | magenta |
| PC2 `zeta-calc-second` | jaune (inchangé) |
| PC3 `zeta-backup` | cyan |
| PC4 `zeta-secure` | vert (inchangé) |
| PC5 `zeta-monitor` | couleur dédiée (ajouté 20/09/2026, voir `MACHINES` dans le code) |

### zeta_tmux.sh — session cluster 4 panneaux + fenêtre PC5

Script `scripts/zeta_tmux.sh` — crée (ou reprend) la session tmux `zeta-cluster` :

```bash
# Lancer la session cluster
zeta-cluster       # alias ~/.bashrc PC1

# Disposition des panneaux (fenêtre principale) :
# ┌─────────────────────┬─────────────────────┐
# │ PC2 zeta-calc-second│ PC4 zeta-secure      │
# │ fond JAUNE (colour3)│ fond NOIR (colour0)  │
# ├─────────────────────┼─────────────────────┤
# │ PC3 zeta-backup     │ PC1 local + monitor  │
# │ fond CYAN (colour6) │ fond MAGENTA (colour5│
# └─────────────────────┴─────────────────────┘
#
# Fenêtre "PC5" dédiée (ajoutée 20/09/2026, distincte de la fenêtre principale) :
# ┌─────────────────────────────────────────────┐
# │ htop en direct sur PC5 (pseudo-terminal)     │
# ├─────────────────────────────────────────────┤
# │ shell SSH libre sur PC5                      │
# └─────────────────────────────────────────────┘
```

Les couleurs utilisent `tmux select-pane -P 'bg=colourX,fg=colourY'` — chaque panneau SSH
change de couleur dès l'ouverture de la connexion, permettant d'identifier la machine au premier coup d'œil.
La fenêtre PC5 se connecte au nœud exactement comme les panneaux PC2/PC3 (via le bastion), et
s'ouvre sans prendre le focus pour préserver le comportement de démarrage sur la fenêtre principale.

### Alias ~/.bashrc sur PC1

```bash
alias zeta-cluster='bash ~/projet_zeta/scripts/zeta_tmux.sh'
```

---

## 18. PC5 — zeta-monitor (nœud monitoring)

> Ajouté le 2026-09-20 — PC5 n'est ni un nœud de calcul ni un relais backup : il porte
> uniquement le dashboard/tmux de monitoring, joignable exactement comme PC2/PC3
> (`ProxyJump` via le bastion PC4).

| Composant | Détail |
|-----------|--------|
| Modèle | Compaq CQ57 Notebook PC |
| OS | Debian 12 |
| CPU | AMD E-300 APU · 2C |
| RAM | 2 Go (1,5 Gio visibles) |
| DD | HDD 320 Go |
| IP locale | *(interne, non divulguée)* ✅ |
| User | `hprzeta` |
| Hostname | `zeta-monitor` |
| Alias SSH | `zeta-monitor` |
| Clé SSH | dédiée (même clé que PC2/PC3/PC4 sur `Riemann_Lab_IA`) |
| Rôle | Dashboard `zeta_monitor.py` (5/5) · fenêtre tmux dédiée · alias `zeta-webmonitor` en préparation |
| Statut | ✅ Opérationnel depuis 2026-09-20 |

> ⚠️ Divergence pré-existante (hors périmètre PC5) : la branche `Riemann_Lab_C` utilise une
> clé SSH différente de `Riemann_Lab_IA` pour PC2/PC3/PC4 — PC5 suit la convention
> `Riemann_Lab_IA` sur les deux branches, sans convertir les entrées existantes.

---

## Voir aussi

- [[Plancher-Hardware-Architecture]] — limites hardware, mur de latence
- [[Etape-1-Calcul-des-zeros-non-triviaux]] — pipeline v12
- [[STACK]] — roadmap, outils, matériel
- [[Guide-Linux-Commandes]] — §12 tmux, §15 Python 3.5 compat
- [[JOURNAL]] — entrée 2026-06-16 : monitor 4/4 + zeta_tmux.sh ; 2026-09-20 : PC5 ajouté (monitor 5/5)

---

> **Fichier :** Architecture-Cluster-Zeta.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-12-14 (inventaire matériel ; CUDA, réseau PC3, dnsmasq) ; 2026-09-26 (ajout PC5 §18 ; purge des identifiants réseau — IPs, DDNS, IPv6, chemins de clés SSH — dans tout le document, cf. session du 26/09)

*Architecture-Cluster-Zeta.md · wiki racine · branche master · hprzeta · MAJ 2026-09-26 · 12 novembre 2026 (lien vers le §18 corrigé) · 11 novembre 2026 (matériel de PC3 corrigé d'après mesure) · 12 novembre 2026 (pages renommées sans accents : liens mis à jour, D26) · 14 novembre 2026 (note « Provisoire » sur PasswordAuthentication, l. 203) · 793 lignes · 8 décembre 2026 (chemins personnels remplacés) · 8 décembre 2026 (durée v12 à T=100 000 recalée sur le journal) · 14 décembre 2026 (inventaire matériel : RAM de PC1, disques de PC2, système de PC3, fiche de PC5) · 14 décembre 2026 (CUDA de PC1, carte réseau et dnsmasq de PC3)*
