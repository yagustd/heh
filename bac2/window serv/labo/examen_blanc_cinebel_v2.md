# Entraînement examen : Cinebel.lan (2 sessions d'1 h)

Conditions : sans notes, chronométré. Un Windows Server 2025 en anglais + un client Windows 11, en réseau interne.
À la fin de la session 2 : plan de sauvegarde **à l'écrit**.

---

# SESSION 1 : DNS + DHCP (1 h)

Société Cinebel.lan (200 personnes), réseau 172.16.20.0/24

Informations de l'entreprise :
- Serveur principal (DNS + DHCP) : 172.16.20.1
- Serveur web : 172.16.20.5
- Connexion internet haut débit : 172.16.20.254
- Connexion internet bas débit : 172.16.20.253

Demandes du client :
1) Les serveurs de l'entreprise doivent être joignables par leur nom, et on doit aussi pouvoir retrouver leur nom à partir de leur adresse.
2) Le site web doit être accessible via www.cinebel.lan et streaming.cinebel.lan
3) Tout le monde a accès à internet.
4) Les employés doivent pouvoir joindre les serveurs de partenaire.lan
5) Deux nouveaux PC doivent être déclarés : PC-TEST (172.16.20.150), ajouté en ligne de commande, et PC-TEST2 (172.16.20.151), ajouté en modifiant directement le fichier de zone.
6) Les PC reçoivent leur configuration automatiquement. Les invités sont sur le bas débit, les autres sur le haut débit.
7) Les adresses des serveurs et des passerelles ne doivent jamais être données à un PC.
8) Le PC de la directrice doit toujours avoir la même adresse (172.16.20.100).
9) Le service informatique doit pouvoir administrer le serveur à distance (bureau à distance), de façon sécurisée.
10) **[Bonus]** Les noms de l'entreprise doivent être protégés contre la falsification.

---

# SESSION 2 : AD + dossiers partagés (1 h)

Domaine : `cinebel.lan`

Organigramme :

```
            DIRECTION
                |
   ------------------------------
   |                            |
PRODUCTION                   SUPPORT
   |                            |
 -----------               -----------
 |         |               |         |
Tournage Postprod     Informatique Juridique
```

Demandes du client :
1) Au moins 2 utilisateurs par service (1 pour la Direction).
2) Les noms de connexion sont prenom.nom. Le mot de passe de départ est `Cinebel2026!` et doit être changé à la première connexion.
3) Horaires de connexion :
   - Direction : du lundi au vendredi, de 8h30 à 18h30
   - Production : du lundi au samedi, de 7h à 22h
   - Support : aucune restriction
4) Les employés du Juridique se connectent avec @legal.lan
5) Les employés de Postproduction retrouvent leur bureau et leurs documents sur n'importe quel PC.
6) Chaque service a un espace de stockage :
   - Direction : lecture et écriture partout
   - Tournage : lecture/écriture chez eux, lecture chez Postproduction
   - Postproduction : lecture/écriture chez eux, lecture chez Tournage
   - Informatique : lecture/écriture chez eux
   - Juridique : lecture/écriture chez eux
   - Mehdi Aouad (Informatique) peut aussi écrire dans tout Production
   - Un espace d'archives : tout le monde peut lire, seuls Juridique et Informatique peuvent écrire
   - Un espace commun où tout le monde peut lire et écrire
7) Limites d'espace : Production 10 Go, Support 2 Go. Les archives peuvent dépasser 20 Go mais l'administrateur doit être prévenu.
8) Si un fichier est supprimé par erreur, on doit pouvoir le retrouver.
9) Si un compte ou une UO est supprimé par erreur, on doit pouvoir le retrouver.
10) L'entreprise veut garder une copie de ses comptes et de ses fichiers.
11) **À l'écrit** : rédige le plan de sauvegarde (quoi, quand, où, conservation, test de restauration).
12) **[Bonus]** Les mots de passe doivent être solides et changés tous les 30 jours. Après 3 erreurs, le compte est bloqué 15 minutes.
13) **[Bonus, si GPO vues]** Chaque employé voit directement l'espace de son service sur son PC. Le Juridique ne peut pas modifier les paramètres du PC.

---

# Pour te corriger (à lire après)

DNS / DHCP :
- Nombre d'adresses à prévoir : 200 + 20 % = 240.
- Note ta plage, la durée du bail et tes choix.
- Teste depuis le client : noms, alias, inverse, partenaire, internet, adresse reçue, connexion à distance.

AD / partages :
- Les horaires à la demi-heure ne se règlent qu'à l'heure près : note ton arrondi.
- Teste au moins une connexion par UO et par suffixe.
- Teste chaque permission avec un vrai utilisateur, la restauration d'un fichier et celle d'un objet AD supprimé.
- Plan de sauvegarde : il doit répondre à quoi, quand, où, combien de temps, et comment tu testes la restauration.
- Un point non testé est souvent un point perdu : garde 5 minutes à la fin.
