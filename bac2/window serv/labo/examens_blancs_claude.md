# Entraînement examen : 2 cahiers des charges

Conditions : sans notes, chronométré (3 h 30 par cahier). Serveur Windows Server 2025 en anglais + un client Windows 11. À la fin, rédige à l'écrit ton plan de sauvegarde.

---

# CAHIER 1 : Société Mecanix.lan (150 personnes)

Adresse réseau : 192.168.10.0/24

Organigramme :

```
              DIRECTION
                  |
   -----------------------------------
   |                |                |
PRODUCTION      LOGISTIQUE     ADMINISTRATION
   |                |                |
 ---------       ---------        ---------
 |       |       |       |        |       |
Atelier Qualité Entrepôt Transport Compta  Accueil
```

Informations de l'entreprise :
- Serveur web : 192.168.10.5
- Connexion internet haut débit : 192.168.10.254
- Connexion internet bas débit : 192.168.10.253

Demandes du client :
1) Tout le monde a accès à internet automatiquement. Les visiteurs sont sur le bas débit, les autres sur le haut débit.
2) Horaire de connexion : du lundi au vendredi, de 7h30 à 17h30. Les employés du Transport travaillent aussi le samedi, de 6h à 20h.
3) Chaque service a un espace de stockage :
   - Direction : lecture et écriture partout
   - Atelier : lecture/écriture chez eux, lecture chez Qualité
   - Qualité : lecture/écriture chez eux, lecture chez Atelier
   - Entrepôt : lecture/écriture chez eux, lecture chez Transport
   - Transport : lecture/écriture chez eux
   - Comptabilité : lecture/écriture chez eux
   - Accueil : lecture/écriture chez eux, lecture chez Comptabilité
   - Sofia Renard (Qualité) peut aussi écrire chez Atelier
   - Un espace commun où tout le monde peut lire et écrire
4) Chaque service a droit à 2 Go (prévenir à 1,5 Go). Pas de limite pour la Direction.
5) Le site de l'intranet doit être accessible via www.mecanix.lan
6) Les employés de la Logistique se connectent avec @logistique.lan
7) Les employés de la Direction retrouvent leur bureau et leurs documents sur n'importe quel PC.
8) 
9) Les noms de connexion sont prenom.nom. Les mots de passe sont courts et simples (6 caractères).
10) Si un fichier ou un compte est supprimé par erreur, on doit pouvoir le retrouver.
11) 
12) Le service informatique doit pouvoir administrer le serveur à distance, de façon sécurisée.
13) L'entreprise veut garder une copie de ses comptes et de ses fichiers.

Au moins 2 utilisateurs par service.

---

# CAHIER 2 : Société Cinebel.lan (200 personnes)

Adresse réseau : 172.16.20.0/24

Organigramme :

```
              DIRECTION
                  |
   -----------------------------------
   |                |                |
PRODUCTION       DIFFUSION        SUPPORT
   |                |                |
 -----------     ---------        ---------
 |         |     |       |        |       |
Tournage Postprod Cinémas Streaming Informatique Juridique
```

Informations de l'entreprise :
- Serveur web : 172.16.20.5
- Second serveur de noms (de secours) : 172.16.20.9
- Connexion internet haut débit : 172.16.20.254
- Connexion internet bas débit : 172.16.20.253
- Entreprise partenaire : `partenaire.lan`, son serveur de noms est 192.168.50.10

Demandes du client :
1) Tout le monde a accès à internet automatiquement. Les invités sont sur le bas débit, les autres sur le haut débit.
2) Horaire de connexion :
   - Direction et Diffusion : du lundi au vendredi, de 8h30 à 18h30
   - Production : du lundi au samedi, de 7h à 22h
   - Support : aucune restriction
3) Chaque service a un espace de stockage :
   - Direction : lecture et écriture partout
   - Tournage : lecture/écriture chez eux, lecture chez Postproduction
   - Postproduction : lecture/écriture chez eux, lecture chez Tournage
   - Cinémas : lecture/écriture chez eux, lecture chez Streaming
   - Streaming : lecture/écriture chez eux, lecture chez Cinémas
   - Informatique : lecture/écriture chez eux
   - Juridique : lecture/écriture chez eux
   - Mehdi Aouad (Informatique) peut aussi écrire dans tout Production
   - Un espace d'archives : tout le monde peut lire, seuls Juridique et Informatique peuvent écrire
   - Un espace commun où tout le monde peut lire et écrire
4) Limites d'espace : Production 10 Go, Diffusion 5 Go, Support 2 Go. Les archives peuvent dépasser 20 Go mais l'administrateur doit être prévenu.
5) Chaque employé a un espace personnel de 1 Go (3 Go pour la Direction), disponible sur son PC sous la lettre H.
6) Le site web doit être accessible via www.cinebel.lan et streaming.cinebel.lan
7) Les employés doivent pouvoir joindre les serveurs de partenaire.lan
8) Les employés de Diffusion se connectent avec @diffusion.lan, ceux du Juridique avec @legal.lan
9) Les employés de Postproduction retrouvent leur bureau et leurs documents sur n'importe quel PC.
10) Les employés de Diffusion ont le logo de la société en fond d'écran. Le Juridique ne peut pas modifier les paramètres du PC. Chaque employé voit directement l'espace de son service sur son PC.
11) Les noms de connexion sont prenom.nom. Le mot de passe de départ est `Cinebel2026!` et doit être changé à la première connexion. Les mots de passe doivent être solides et changés tous les 30 jours. Après 3 erreurs, le compte est bloqué 15 minutes.
12) Les sessions se verrouillent après 10 minutes d'inactivité.
13) Le PC de la directrice doit toujours avoir la même adresse (172.16.20.100).
14) Si un fichier ou un compte est supprimé par erreur, on doit pouvoir le retrouver.
15) Seule l'équipe Informatique peut administrer le serveur à distance, de façon sécurisée.
16) L'entreprise veut garder une copie de ses comptes et de ses fichiers, tous les jours.
17) **[Bonus]** Si le serveur de noms principal tombe en panne, les noms doivent continuer à fonctionner. Les noms de l'entreprise doivent être protégés contre la falsification.

Au moins 2 utilisateurs par service.

---

# Pour te corriger (à lire après)

- Nombre d'adresses à prévoir : Mecanix = 150 + 20 % = **180** ; Cinebel = 200 + 20 % = **240**.
- Les horaires à la demi-heure ne se règlent qu'à l'heure près : décide et note ton arrondi.
- Les passerelles, le serveur web et les autres adresses fixes ne doivent pas être distribués par le DHCP.
- La politique de mot de passe se règle au niveau du **domaine**, pas sur le serveur local.
- Tout ce qui est « chaque employé voit… » ou « ne peut pas… » passe par les stratégies de groupe.
- À l'écrit : plan de sauvegarde (quoi, quand, où, conservation, test de restauration).
