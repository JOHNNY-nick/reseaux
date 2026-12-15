# TP1 – Configuration du NAT sur routeurs Cisco

## Plan d'adressage

| Routeur | Interface | Adresse | Rôle |
|---|---|---|---|
| Tanger | Fa0/0 | 10.1.2.5/30 | lien vers Rabat |
| Tanger | Lo11 / Lo21 / Lo31 | 172.16.1.1 / 172.16.2.1 / 172.16.3.1 (/24) | LAN Nord |
| Tanger | Lo22 | 172.20.2.2/24 | adresse dupliquée |
| Rabat | Fa0/0 | 10.1.2.6/30 | inside |
| Rabat | Fa1/0 | 196.2.3.65/28 | outside (réseau public) |
| Casa | Fa1/0 | 196.2.3.66/28 | outside (réseau public) |
| Casa | Fa0/0 | 10.3.4.1/30 | inside |
| Agadir | Fa0/0 | 10.3.4.2/30 | lien vers Casa |
| Agadir | Lo41 / Lo51 / Lo61 | 192.168.4.1 / 192.168.5.1 / 192.168.6.1 (/24) | LAN Sud |
| Agadir | Lo22 | 172.20.2.2/24 | adresse dupliquée |

## Adresses publiques utilisées par le NAT

| Usage | Adresse publique |
|---|---|
| Pool PAT Rabat (L11, L21) | 196.2.3.67 – 196.2.3.68 |
| Pool PAT Casa (L41, L51) | 196.2.3.69 – 196.2.3.70 |
| **X.X.X.X** = L61 (Agadir) publié par Casa | 196.2.3.71 |
| **Y.Y.Y.Y** = L31 (Tanger) publié par Rabat | 196.2.3.72 |
| L22 de Tanger publié par Rabat | 196.2.3.73 |
| L22 d'Agadir publié par Casa | 196.2.3.74 |

**Z.Z.Z.Z** : depuis Tanger on pingue **196.2.3.74**, depuis Agadir on pingue **196.2.3.73**.

## Fichiers

| Fichier | Contenu |
|---|---|
| `Tanger.cfg`, `Agadir.cfg` | adresses, route par défaut, mots de passe, Telnet, service password-encryption |
| `Rabat.cfg`, `Casa.cfg` | adresses, routes statiques, NAT, étape par étape |
| `verification.txt` | pings, telnet et commandes `show` pour chaque étape |

Aucune adresse privée n'est routée sur le réseau public : Rabat et Casa ne connaissent
que leurs propres réseaux internes et le réseau 196.2.3.64/28. Les échanges entre Nord et Sud
passent uniquement par le NAT.

## Réponses aux questions

- **Mots de passe en clair dans `show running-config`** : on les masque avec
  `service password-encryption` (et `enable secret` au lieu de `enable password`).
- **Capture Wireshark du ping Tanger (L11) → Casa** : l'adresse source vue entre Rabat et Casa
  n'est pas 172.16.1.1 mais une adresse du pool de Rabat (196.2.3.67, en PAT).
  Depuis Agadir (L41) → Rabat : source 196.2.3.69 (pool de Casa).
- **Ping L11 → L61** : on pingue X.X.X.X = 196.2.3.71. Entre Rabat et Casa :
  source 196.2.3.67, destination 196.2.3.71.
- **Ping L41 → L31** : on pingue Y.Y.Y.Y = 196.2.3.72. Entre Rabat et Casa :
  source 196.2.3.69, destination 196.2.3.72.
- **L22 ↔ L22** : entre Rabat et Casa on voit 196.2.3.73 ↔ 196.2.3.74, ce qui évite le conflit
  des deux adresses 172.20.2.2.

> Différence avec le corrigé fourni : le corrigé place L31 dans l'ACL de NAT dynamique (le ping
> depuis L31 réussirait alors à l'étape 4, alors qu'il doit échouer) et ajoute sur Rabat et Casa
> des routes vers les réseaux privés de l'autre entreprise via le réseau public. Ici, L31 n'est
> traduit qu'à l'étape 5 (NAT statique) et seules les adresses publiques circulent entre Rabat et Casa.
