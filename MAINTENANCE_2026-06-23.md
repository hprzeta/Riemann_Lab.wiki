# 🛠️ Rapport de Maintenance Système — 23 juin 2026

## Contexte

Maintenance préventive sur **PC1 (`riemann@zeta-lab`)** suite à l'apparition d'un écran
**Emergency Mode** au démarrage Ubuntu, accompagné d'un bruit de disque inhabituel.

## 1. Symptômes observés

| Symptôme | Description |
|----------|-------------|
| Emergency Mode au boot | Ubuntu bascule en mode urgence avant le login |
| Bruit disque | Son inhabituel pendant la phase de démarrage |
| Boot normal ensuite | Ctrl+D → login normal, système fonctionnel |

## 2. Cause racine identifiée

Entrée `/etc/fstab` **bloquante** pour le SSD Micron 1100 (`/mnt/vault_rag`) :
systemd cherche l'UUID du SSD, timeout, bascule en Emergency Mode.
Le bruit = HDD `sda` en retry pendant le timeout de montage.

## 3. Diagnostic disque système (`sda`)

- **Modèle** : Seagate BarraCuda ST1000LM035-1RK172 — 1 To — SATA
- **SMART overall** : ✅ PASSED
- **Reallocated/Pending/Uncorrectable** : ✅ 0 / 0 / 0
- **Power_On_Hours** : 3 547 h (~148 jours)
- **Température** : 37 °C
- **Self-test court** : ✅ Completed without error

## 4. Correction appliquée

Ajout de `nofail` dans `/etc/fstab` :
