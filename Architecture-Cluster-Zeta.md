> **Fichier :** Architecture-Cluster-Zeta.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-06-13

# 🖥️ Architecture Cluster Zêta — 3 machines en réseau local

> Réseau local domestique · 3 machines Ubuntu/Debian/Linux Lite
> Interconnexion SSH · 1 Gbit/s · Rôles complémentaires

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
   [IP_PC1]  192.168.1.?  192.168.1.?
```

---

## 2. Fiche de chaque machine

### 🔵 Node 1 — Portable i7 (machine principale)

| Composant | Détail |
|-----------|--------|
| Modèle | Portable Ubuntu 24.04 |
| CPU | Intel Core i7-7500U · 2C/4T · 2.7–3.5 GHz · 14nm |
| RAM | 8 Go DDR4 + 16 Go swap sur `/mnt/data` |
| GPU | NVIDIA GTX 960M · 4 Go VRAM · CUDA 12.2 |
| Réseau | WiFi/Ethernet · [IP_PC1] |
| Rôle | **Calcul principal** · orchestration · git · wiki |
| Pipeline | v12 illinois_refine_arb · 8 workers · 8.8 min T=100k |

### 🟢 Node 2 — HP Compaq 8000 Elite (calcul secondaire)

| Composant | Détail |
|-----------|--------|
| Modèle | HP Compaq 8000 Elite · Debian |
| CPU | Intel Core 2 Quad Q9400 · **4C/4T** · 3.0 GHz · 2009 |
| RAM | 4 slots DDR3 1333 MHz · jusqu'à **16 Go** |
| DD | SATA 80 Go + IDE 500 Go |
| Réseau | Intel 82567H-3 · **1 Gbit/s** filaire |
| Rôle | **Calcul secondaire** · segments lourds T=1M |
| Atout | 4 vrais cœurs FPU (vs 2 sur i7) |

### 🟡 Node 3 — Acer Linux Lite (stockage/backup)

| Composant | Détail |
|-----------|--------|
| Modèle | Acer · Linux Lite · 64 bit |
| CPU | AMD Athlon II x2 215 · 2C · 2.7 GHz · 2009 |
| RAM | 4 Go DDR2 (extensible 8 Go) |
| DD | 1 To Hitachi HDT72101 |
| Réseau | Marvell Yukon 88E8071 · 1 Gbit/s filaire |
| Rôle | **Stockage · backup · monitoring** |
| Services | rclone → Proton Drive · serveur fichiers · logs |

---

## 3. Rôles détaillés

### Node 1 — i7 (orchestrateur)

```
✅ Développement code (VS Code + Claude Code)
✅ Run calcul principal (v12, pipeline Python)
✅ Git push → GitHub (wiki, repo)
✅ Coordination des nodes via SSH
✅ Interface utilisateur principale
```

### Node 2 — HP Q9400 (worker calcul)

```
✅ Calcul segments lourds (grands t, T=1M)
✅ 4 workers parallèles (4 vrais cœurs FPU)
✅ Reçoit les segments via SSH depuis i7
✅ Renvoie les résultats CSV vers i7 ou Node 3
⚙️  À configurer : Python 3.12 + zeta_env + Arb/FLINT
```

### Node 3 — Acer (stockage/backup)

```
✅ Stockage CSV résultats de runs
✅ Backup automatique vers Proton Drive (rclone)
✅ Monitoring des runs (tail logs depuis i7 et HP)
✅ Mirror Git local (avant push GitHub)
✅ Tourne 24h/24 sans surcharger
⚙️  À configurer : rclone + rsync + cron jobs
```

---

## 4. Architecture SSH

```
i7 (maître)
  ├── ssh zeta-hp    → HP Q9400  (calcul)
  └── ssh zeta-acer  → Acer x2   (stockage)

Config ~/.ssh/config sur i7 :
  Host zeta-hp
      HostName 192.168.1.XX
      User [user_hp]
      IdentityFile ~/.ssh/zeta_cluster

  Host zeta-acer
      HostName 192.168.1.XX
      User [user_acer]
      IdentityFile ~/.ssh/zeta_cluster
```

### Commandes utiles depuis i7

```bash
# Envoyer un fichier vers HP
scp src/calculs/optimisation/compute_zeros_v12.py zeta-hp:~/projet_zeta/src/

# Récupérer les résultats du HP
scp zeta-hp:~/projet_zeta/calculs/zeros_T1M_segment*.csv ~/projet_zeta/calculs/

# Lancer un calcul sur le HP
ssh zeta-hp "cd ~/projet_zeta && source zeta_env/bin/activate && python src/calculs/optimisation/compute_zeros_v12.py"

# Backup vers Acer
rsync -avz ~/projet_zeta/calculs/ zeta-acer:~/backup/calculs/

# Monitoring run HP depuis i7
ssh zeta-hp "tail -f ~/projet_zeta/logs/run_current.log"
```

---

## 5. Pipeline distribué (futur v13 OS)

```
┌─────────────────────────────────────────────────────┐
│              Pipeline distribué T=1 000 000          │
├─────────────────────────────────────────────────────┤
│                                                      │
│  i7 (orchestrateur)                                  │
│  ├── Segments [14, 333k]      → calcul local        │
│  ├── Segments [333k, 666k]    → ssh zeta-hp         │
│  └── Segments [666k, 1000k]   → ssh zeta-hp         │
│                                                      │
│  HP Q9400 (worker)                                   │
│  ├── 4 workers Illinois/Arb                         │
│  └── Résultats → rsync → zeta-acer (backup)         │
│                                                      │
│  Acer (collecteur)                                   │
│  ├── Agrège les CSV                                  │
│  └── rclone → Proton Drive                          │
│                                                      │
│  Gain estimé : i7 (8W) + HP (4W) = 12 workers       │
│  → T=100k : ~6 min · T=1M : ~25–30 h               │
└─────────────────────────────────────────────────────┘
```

---

## 6. Checklist installation

### Node 2 — HP Q9400

```bash
# À faire une fois connecté en SSH depuis i7 :
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3.12 python3.12-venv python3-pip
sudo apt install -y libmpfr-dev libgmp-dev libflint-dev
cd ~ && mkdir projet_zeta && cd projet_zeta
python3.12 -m venv zeta_env
source zeta_env/bin/activate
pip install mpmath numpy
# Puis : rsync du code depuis i7
```

### Node 3 — Acer

```bash
# Services à installer :
sudo apt install -y rsync rclone
mkdir -p ~/backup/calculs ~/backup/logs ~/backup/pdf
# Configurer rclone → Proton Drive
rclone config
# Cron job backup quotidien :
echo "0 2 * * * rclone copy ~/backup/ protondrive:hprzeta/Riemann_Lab/backup/ --include '*.csv' --include '*.pdf'" | crontab -
```

---

## 7. Estimation gain cluster i7 + HP

| Config | Workers totaux | T=100k | T=1M (v12) | T=1M (OS) |
|--------|---------------|--------|-----------|----------|
| i7 seul | 8 HT (2 FPU) | 8.8 min ✅ | ~37–47 h | ~2–4 h |
| i7 + HP | 8 + 4 = 12 | ~6 min | ~25–30 h | ~1.5–2.5 h |
| + Acer (stockage) | — | — | — | — |

> Le HP apporte 4 vrais cœurs FPU supplémentaires — gain réel ~×1.3 à ×1.5
> (overhead réseau SSH ~5–10% sur segments longs)

---

## Voir aussi

- [[Plancher-Hardware-Architecture]] — limites hardware, mur de latence, OS
- [[Etape-1-Calcul-des-zéros-non-triviaux]] — pipeline v12
- [[STACK]] — roadmap, outils

---

*Architecture-Cluster-Zeta.md · wiki racine · branche master · hprzeta · MAJ 2026-06-13 · 165 lignes*
