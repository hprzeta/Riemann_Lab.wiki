> **Fichier :** Diagnostic-WireGuard-Hotspot.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-07-04

# Diagnostic — Blocage WireGuard sur hotspot mobile

## Contexte
Test de `wg_auto.sh` en mode déplacement, connexion via hotspot mobile (Port_Armel).

## Résultats

| Étape | Résultat |
|---|---|
| Connexion hotspot mobile | OK (IPv4 CGNAT + IPv6 disponible) |
| Tunnel wg0, endpoint IPv4 (DuckDNS) | Handshake : aucune réponse (0 B received) |
| Endpoint basculé en IPv6 | Handshake OK (124 B puis 744 B received, keepalive stable ~3 min) |
| Ping [WG_PC4] (endpoint IPv6) | KO — 100% perte, avant et après délai de 150s |
| SSH TCP port 22 vers [WG_PC4] | KO — timeout total |
| Test MTU (ping -s 8) | KO aussi — fragmentation écartée comme cause |

## Conclusion
- IPv4 : hotspot bloque le handshake (CGNAT/DPI) → confirmé.
- IPv6 : handshake + keepalive OK, mais **aucune donnée applicative** ne traverse (ni ICMP ni TCP), même après attente et à taille de paquet minimale.
- Cause probable : filtrage pf sur PC4 (OpenBSD) au niveau du forwarding, ou DPI/NAT plus fin de l'opérateur mobile bloquant le trafic de données soutenu au-delà du handshake.
- Non résolu à distance : PC4 n'est joignable que via ce tunnel, donc logs pf inaccessibles depuis le hotspot.

## Prochaine étape
Vérifier les logs et règles pf sur PC4 en LAN maison (comparer avec §7 du wiki réseau). Endpoint `wg0.conf` restauré en IPv4 (`[DDNS_PC4]:51820`) après le test.

## ⚠️ Piège — le dispatcher `99-wg-auto` interfère avec le diagnostic manuel

Pendant ce test, `wg0` a été retrouvé **remonté tout seul** entre deux vérifications, alors
qu'il venait d'être descendu manuellement (`wg-quick down`). Cause probable : le dispatcher
NetworkManager `/etc/NetworkManager/dispatcher.d/99-wg-auto` s'est redéclenché sur un
événement réseau du hotspot (ex. renouvellement DHCP) et a relancé `wg_auto.sh --quiet`
— qui, détectant le mode déplacement avec `wg0` down, l'a remonté automatiquement avec
le fichier de config tel quel à ce moment (comportement normal du script, mais gênant
pour un debug pas-à-pas).

**Solution pour un diagnostic manuel propre :** désactiver temporairement le dispatcher
avant de manipuler `wg0` à la main, puis le réactiver après :
```bash
sudo chmod -x /etc/NetworkManager/dispatcher.d/99-wg-auto   # désactive
# ... manipulations manuelles de wg0 ...
sudo chmod +x /etc/NetworkManager/dispatcher.d/99-wg-auto   # réactive
```

Leçon annexe : bien exécuter la commande de sauvegarde (`cp wg0.conf wg0.conf.bak-ipv4`)
*avant* toute modification d'endpoint — dans cette session elle n'avait pas été lancée,
sans conséquence ici car le fichier est resté cohérent, mais à ne pas oublier la prochaine fois.

---
*Diagnostic-WireGuard-Hotspot.md · wiki racine · branche master · hprzeta · MAJ 2026-07-04 · 45 lignes*
