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

---
*Diagnostic-WireGuard-Hotspot.md · wiki racine · branche master · hprzeta · MAJ 2026-07-04 · 27 lignes*
