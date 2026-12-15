# Configuration des serveurs AAA (Packet Tracer)

Dans Packet Tracer : cliquer sur le serveur > onglet **Services** > **AAA**.

## TACACS+ Server (192.168.2.2)
- Service : **On**
- Network Configuration : Client Name `R2`, Client IP `192.168.2.1`, Secret `tacacspa55`, Server Type **Tacacs**
- User Setup : Username `Admin2`, Password `admin2pa55`

## RADIUS Server (192.168.3.2)
- Service : **On**
- Network Configuration : Client Name `R3`, Client IP `192.168.3.1`, Secret `radiuspa55`, Server Type **Radius**
- User Setup : Username `Admin3`, Password `admin3pa55`

Dans l'activité, ces entrées sont normalement déjà présentes : il suffit de les vérifier.
