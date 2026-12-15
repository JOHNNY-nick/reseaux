# TP2 – 26.2.5 Packet Tracer : Configure AAA Authentication on Cisco Routers

## Objectifs
- **R1** : authentification AAA locale pour la console, puis pour les lignes VTY en SSH.
- **R2** : authentification AAA par serveur **TACACS+** (192.168.2.2).
- **R3** : authentification AAA par serveur **RADIUS** (192.168.3.2).

## Comptes et clés

| Routeur | Utilisateur | Mot de passe | Serveur | Clé |
|---|---|---|---|---|
| R1 | Admin1 | admin1pa55 | local | – |
| R2 | Admin2 | admin2pa55 | TACACS+ 192.168.2.2 | tacacspa55 |
| R3 | Admin3 | admin3pa55 | RADIUS 192.168.3.2 | radiuspa55 |

## Fichiers
- `R1.cfg`, `R2.cfg`, `R3.cfg` : commandes IOS
- `serveurs.md` : vérification des services AAA sur TACACS+ Server et RADIUS Server

## Vérification
- R1 : quitter la console (`exit`) puis se reconnecter avec Admin1 / admin1pa55.
- PC-A : `ssh -l Admin1 192.168.1.1` (mot de passe admin1pa55).
- R2 / R3 : quitter la console puis se reconnecter avec Admin2 / admin2pa55 ou Admin3 / admin3pa55.
- `show running-config | include aaa`, `debug aaa authentication`.

> Les adresses, noms et mots de passe sont ceux de l'activité Cisco standard ; vérifier
> qu'ils correspondent aux consignes affichées dans le fichier .pka.
