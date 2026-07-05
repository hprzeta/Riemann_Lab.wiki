> **Fichier :** Diagnostic-WireGuard-Hotspot.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-07-04

# Diagnostic — Blocage WireGuard sur hotspot mobile

## 1. Contexte

Test de `wg_auto.sh` en mode déplacement, connexion via hotspot mobile (Port_Armel).
Objectif : valider la bascule automatique maison/déplacement de PC1 en conditions réelles.

## 2. Principe — handshake vs transport de données

Un tunnel WireGuard fonctionne en deux temps distincts, qui peuvent être bloqués
indépendamment l'un de l'autre par un réseau intermédiaire :

1. **Handshake** : poignée de main cryptographique initiale + paquets `keepalive`
   périodiques. Paquets très petits et peu fréquents.
2. **Transport de données** : trafic applicatif réel (ping, SSH, synchronisation
   cluster). Paquets plus gros et/ou plus soutenus dans le temps.

Un opérateur mobile ou un pare-feu peut laisser passer le premier tout en filtrant
le second (DPI ciblant le trafic soutenu, NAT asymétrique, règle de pare-feu trop
restrictive côté serveur). C'est exactement ce qui a été observé ici.

## 3. Résultats des tests

| Étape | Résultat |
|---|---|
| Connexion hotspot mobile | OK (IPv4 CGNAT + IPv6 disponible) |
| Tunnel wg0, endpoint IPv4 (DuckDNS) | Handshake : aucune réponse (0 B received) |
| Endpoint basculé en IPv6 ([[IPV6]]:51820) | Handshake OK (124 B puis 744 B received, keepalive stable ~3 min) |
| Ping [WG_PC4] (endpoint IPv6) | KO — 100 % perte, avant et après délai de 150 s |
| SSH TCP port 22 vers [WG_PC4] | KO — timeout total |
| Test MTU (`ping -s 8`) | KO aussi — fragmentation écartée comme cause |

## 4. Schéma — déroulé du diagnostic

![Schéma diagnostic WireGuard hotspot](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/docs/images/schema_diagnostic.png)

## 5. Interférence observée — dispatcher NetworkManager

Pendant les vérifications manuelles, le dispatcher `/etc/NetworkManager/dispatcher.d/99-wg-auto`
s'est redéclenché seul suite à un renouvellement DHCP sur le hotspot, remontant `wg0`
automatiquement. Comportement correct du script en soi, mais source de confusion pour
du débogage manuel pas-à-pas.

**Bonne pratique retenue** : désactiver temporairement le dispatcher pendant une session
de diagnostic manuel :
```bash
sudo chmod -x /etc/NetworkManager/dispatcher.d/99-wg-auto
# ... tests manuels ...
sudo chmod +x /etc/NetworkManager/dispatcher.d/99-wg-auto
```

## 6. Conclusion

- **IPv4** : le hotspot bloque le handshake (CGNAT/DPI) → confirmé.
- **IPv6** : handshake + keepalive OK, stables dans le temps, mais **aucune donnée
  applicative** ne traverse (ni ICMP ni TCP), même après attente et à taille de
  paquet minimale.
- **Cause probable** : filtrage `pf` sur PC4 (OpenBSD) au niveau du forwarding vers
  `[RESEAU_WG]`, ou DPI/NAT plus fin de l'opérateur mobile bloquant spécifiquement
  le trafic de données soutenu au-delà du handshake.
- **Non résolu à distance** : PC4 n'est joignable que via ce tunnel, donc logs `pf`
  inaccessibles depuis le hotspot.

## 7. Vue globale — automatisation maison / déplacement

Indépendamment de ce blocage réseau ponctuel, l'automatisation de `wg_auto.sh`
elle-même fonctionne correctement dans les deux contextes (maison et déplacement),
déclenchée soit par le dispatcher réseau, soit par `zeta_tmux.sh` au lancement du
cluster.

![Schéma automatisation wg_auto.sh](https://github.com/hprzeta/Riemann_Lab/blob/Riemann_Lab_IA/docs/images/schema_automatisation.png)

**Point de vigilance** : un handshake réussi ne garantit pas que le tunnel transporte
des données — c'est une limite réseau externe, pas un défaut du script.

## 8. Prochaine étape

Vérifier les logs et règles `pf` sur PC4 en LAN maison (comparer avec §7 du wiki
réseau). Endpoint `wg0.conf` restauré en IPv4 (`[DDNS_PC4]:51820`)
après le test.

## Voir aussi

- [[JOURNAL]] — historique daté, append-only
- [[STACK]] — outils, roadmap, matériel, formation
- [[Guide-Linux-Commandes]] — §18, commandes réseau

---
*Diagnostic-WireGuard-Hotspot.md · wiki racine · branche master · hprzeta · MAJ 2026-07-04 · 95 lignes*
