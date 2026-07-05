> **Fichier :** Diagnostic-WireGuard-Hotspot.md · **Dossier :** wiki (racine)
> **Branche :** master (wiki) · **Auteur :** hprzeta · **MAJ :** 2026-07-05 (fix confirmé)

# Diagnostic — Blocage WireGuard sur hotspot mobile ✅ RÉSOLU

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

## Conclusion (mise à jour — cause racine trouvée)
- IPv4 : hotspot bloque le handshake (CGNAT/DPI) → confirmé, non résolu (contournable en IPv6).
- IPv6 : handshake + keepalive OK, mais **aucune donnée applicative** ne traverse (ni ICMP ni TCP) → **ce n'était pas pf, ni le hotspot** : voir cause racine ci-dessous.
- pf sur PC4 : règles vérifiées en LAN maison (`doas pfctl -sr`), **rien ne bloquait** — `pass in on wg0 all flags S/SA` (TCP) et `pass in inet proto icmp all icmp-type echoreq` (toute interface) autorisent bien le trafic.

## 🎯 Cause racine — AllowedIPs vide pour le peer PC1 sur PC4

`doas wg show wg0` sur PC4 a révélé deux peers :
```
peer: [CLE_PUB_TEL]
  allowed ips: [WG_PC1]/32, [WG_TEL]/32   ← doublon, [WG_PC1]/32 ne devrait pas être ici

peer: [CLE_PUB_PC1]   ← PC1
  allowed ips: (none)                       ← ⚠️ rien n'est autorisé pour PC1 !
```

Un `/32` WireGuard ne peut appartenir qu'à un seul peer dans la table de routage du noyau.
`/etc/hostname.wg0` contenait une ligne `wgaip [WG_PC1]/32` en trop sous le bloc `wgpeer
6euaNc/...` (en plus de son légitime `wgaip [WG_TEL]/32`), ce qui volait l'IP `[WG_PC1]/32`
au peer PC1 — pourtant bien déclarée pour lui via la ligne `!wg set ... allowed-ips
[WG_PC1]/32` plus haut dans le même fichier.

**Pourquoi le handshake/keepalive fonctionnaient quand même :** ces paquets de contrôle
n'ont pas de charge IP interne, donc ils ne sont pas soumis au filtrage `AllowedIPs` — seul
le trafic de données réel (ping, SSH...) est concerné, d'où le symptôme trompeur
« tunnel qui a l'air OK mais rien ne passe ».

### Correctif appliqué (2026-07-04, en LAN maison, sans coupure du tunnel actif de l'autre peer)
```bash
# Live — via wg set (remplace la liste allowed-ips de chaque peer)
doas wg set wg0 peer [CLE_PUB_TEL] allowed-ips [WG_TEL]/32
doas wg set wg0 peer [CLE_PUB_PC1] allowed-ips [WG_PC1]/32

# Persistant — retire la ligne wgaip en trop dans /etc/hostname.wg0
doas sed -i '/^wgaip [WG_PC1]\/32$/d' /etc/hostname.wg0
```
Vérifié après coup : `6euaNc` → `[WG_TEL]/32` seul, `vRmx` (PC1) → `[WG_PC1]/32`. Les deux
correctifs (live + fichier) sont appliqués — survivra à un reboot de PC4.

## ✅ Confirmation — retest hotspot mobile du 05/07/2026

Retest depuis le même hotspot mobile (`Port_Armel`), endpoint IPv6, après le correctif :

| Test | Résultat |
|---|---|
| Handshake WireGuard (IPv6) | OK — `6 secondes`, `604 B received` |
| `ping [WG_PC4]` (PC4, gateway VPN) | ✅ 0% perte, RTT 42-52 ms |
| SSH TCP port 22 → `[WG_PC4]` | ✅ `succeeded` |
| `ping [IP_PC2]` (PC2, via tunnel) | ✅ 0% perte, RTT 40-55 ms |
| `ping [IP_PC3]` (PC3, via tunnel) | ✅ 0% perte, RTT 36-55 ms |

**Le correctif `AllowedIPs` sur PC4 est confirmé effectif** — le tunnel transporte
maintenant les données réelles (pas seulement le handshake/keepalive), et l'accès à
l'ensemble du cluster LAN (PC2/PC3) fonctionne en déplacement via l'endpoint IPv6.

Endpoint `wg0.conf` sur PC1 remis en IPv4/hostname (`[DDNS_PC4]:51820`)
après le test — le blocage handshake IPv4 par ce forfait mobile reste, lui, non résolu
(nécessite l'endpoint IPv6 à chaque déplacement avec ce forfait précis).

## Prochaine étape
Terminé pour ce forfait/hotspot. Reste en option : tester avec un autre opérateur/SIM
pour voir si le blocage IPv4 est spécifique à ce forfait (voir hypothèse initiale).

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
*Diagnostic-WireGuard-Hotspot.md · wiki racine · branche master · hprzeta · MAJ 2026-07-05 · 96 lignes*
