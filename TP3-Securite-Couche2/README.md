# TP3 – 6.3.1.2 Packet Tracer : Layer 2 Security

## Objectifs
1. Faire de **Central** le pont racine (root bridge) et de **SW-1** le pont racine secondaire.
2. Protéger le spanning-tree : **PortFast** et **BPDU Guard** sur les ports d'accès de SW-A et SW-B,
   **Root Guard** sur les ports de SW-1 et SW-2 qui mènent vers SW-A et SW-B.
3. Activer la **sécurité des ports** sur SW-A et SW-B (2 MAC max, sticky, violation shutdown).
4. Désactiver les ports inutilisés.

## Fichiers
- `Central.cfg`, `SW-1.cfg`, `SW-2.cfg`, `SW-A.cfg`, `SW-B.cfg`

## Vérification
```
show spanning-tree               (Central doit être "This bridge is the root")
show spanning-tree summary
show port-security
show port-security interface fa0/1
show interfaces status
```

> Les numéros de ports sont ceux de l'activité Cisco standard (accès fa0/1–fa0/22,
> liaisons montantes fa0/23–fa0/24). Les vérifier sur la topologie du fichier .pka avant de coller.
