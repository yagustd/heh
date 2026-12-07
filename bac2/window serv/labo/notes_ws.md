# WINDOWS SERVER 2026

## tp1: configuration


### configurations:
- changer nom de la machine: avc sysdm.cpl ou direct sur local server appuyer sur computer name et le changer
- config adresse ip: en travailleant solo sans routeurs il faut que la connection soit en privé(seules les vm se parlent) ou interne (mm le pc parle avc les vm), pour cela faut utiliser ncpa.cpl puis proprieties

### test
ping client et server: faut d'abord donner à mon client une adresse ip aussi, j'ai galere car le parefeu ne me le permettait pas. pour desactiver le parefeu taper sur powershell en tant que admin:
Set-NetFirewallProfile -All -Enabled False

### RDP
- faut faire en sorte que celle ci ne soit pas exposé sur internet.
- pour l'activation aller dans systeme puis bureau à distance ensuite activer le bureau à distance en cochant "require device to use nla to connect"
- on doit aussi det qui a le droiot de se connecter en rdp, par defaut c'es tt les admin.
pour tester on cree testRDP via: win+x, computer menagement, local users and groups, users et clic droit new user.
- puis dans groupe on va associer au remote desktop users le groupe que on a crée
- pour tester: aller sur le client et on se connecte via l'adresse ip de notre server.un message d'avertissement va se generer en disant: impossible de verifier l'identité de l'ordinateur distant. voulez vous vraiment vous connecter


## tp2: dns et dnssec
je vais adapter ce tp à condition d'exam, pas de dns secondaire
mais au cas ou ce qu'il aurait du etre fait sur le server secondaire est:
- creer une nouvelle zone avec le mm nom que le dns principal avc la mm adresse ip
- lorsque on valide une erreur s'affiche ou on nous dit que la recup de la zone a ete unsuccessful, donc ce qu'il faut faire sur le server principal est de authoriser le transfer de zone sur le serveur principal
- pour faire ca, on ajoute un nouveau enregistrement A pour le serveur secondaire avc le nom du serveur et son adresse ip

### creation de zone (etapes)
- acceder à dsn manager
- creation de zone dans le forward lookup zone via action> new zone> nommer societe.lan
- selectioner la zone cree (type zone: primaire)
- ajouter nouveau host A avc le meme nom que mon server et la mm adresse ip
- configuration de la reverse lookup zone
- selectioner zone primaire > ipv4> net ID: adresse ip de mon reseau
- ajout pointer dans la zone inverse avc l'adresse ip vers le bon hote
- pour tester: NSlookup l'adresse ip du server et www.nomdemazone.lan

### signature de la zone avec DNSSEC
déjà, pq signer la zone avc dnssec? par defaut le protocole dns est vulnerable à des attaques comme:
- cache poisoning et DNS spoofing: detournement du trafic vers un serveur malveillant
- ddos attack: type de  distributed denial of service, où en s'appuyant sur le protocol ddns on va emettre du trafic à une destination cible

COMMENT SIGNER UNE ZONE AVC DNSSEC:
- clic droit sur zone > DNSSEC > sign the zone
- utiliser les parametres par defaut pour la signaure
- pour verifier si c'est bien signé: Get-DnsServerZone
- pour verifier un nom inexistant faut faire nslookup

## tp3: DHCP
pour tester si le client a bien recu une nouvelle adresse ip apd de mon server dhcp utiliser les commandes:
ipconfig /release, ipconfig /renew et ipconfig /all


## tp4: AD
changement policy mot de passe:
- tools > group policy menagement
- ouvrir la foret lan
- aller dans default domain > settings
- aller password policy > clic droit
- aller dans policies > windows settings > security settings
- aller dans account policies et enfin changer les account policies et changer les option de securité  comme demandé
pour tester si tt fonctionne sur client, aller changer le domaine à l'entreprise en utilisant sysdm.cpl et mettre le bon domaine

creation d'un profil itinerant:
faut d'abord creer un groupe global qui regroupe le uo dans lequel on travail.
apres cela ajouter à ce groupe les membres et eventuellement d'autre uo
pour les utilisateur ayant des profils itinerant aller dans proprietés>profile
dans le profile path mettre: \\NOMSERVER\profils$\%nom_utilisateur% 
puis dans pc aller ajouter un dossier profils$
appuyer sur ses proprietées> security>edit
puis ajouter le gg_direction et donner toutes les permissions que nous demande

## Manip 5 : Les dossiers partagés

### 1. Arborescence des dossiers partagés

Créer l'arborescence suivante pour les dossiers partagés de l'entreprise :

```
Partage
├── Direction
├── RH
│   ├── Gestion
│   └── Recrutement
├── Finances
│   ├── Compta
│   └── Investissements
└── Commun
```

### 2. Permissions

La Direction a accès à tous les dossiers en **Modification**.

### 2. Permissions

La Direction a accès à tous les dossiers en **Modification**.

- **Partage**
  - Utilisateurs du domaine : Lecture
- **RH**
  - Tous les utilisateurs des RH : Lecture
  - Agrillo : Modification
- **Gestion**
  - Utilisateurs de Recrutement : Lecture
  - Utilisateurs de Gestion : Modification
- **Recrutement**
  - Utilisateurs de Recrutement : Modification
  - Utilisateurs de Gestion : Lecture
- **Finances**
  - Tous les utilisateurs de Finances : Lecture
  - Colson : Modification
- **Compta**
  - Utilisateurs d'Investissements : Lecture
  - Utilisateurs de Compta : Modification
- **Investissements**
  - Utilisateurs d'Investissements : Modification
  - Utilisateurs de Compta : Lecture
- **Commun**
  - Tous les utilisateurs : Modification

### 3. Les quotas

- Tous les utilisateurs disposent de **1 Go** de données sur le serveur de fichiers (avertissement émis à **0,8 Go**). Ils ne peuvent pas dépasser cette limite.
- La Direction a un quota de **2 Go** (avertissement à **1,8 Go**).

### 4. VSS

Mettre en place le Volume Shadow Copy et le tester sur une suppression de fichier.

### 5. Sauvegarde

Créer une sauvegarde de l'AD ainsi qu'une sauvegarde du dossier partagé.

### À clarifier avec le professeur

- Les quotas s'appliquent-ils à un dossier par utilisateur ou aux dossiers de département ?




### notes
avant de donner des permissions etc faut desactiver l'heritage dans les uo RH et finances
- creer l'arborescence en faisaint un premier dossier Partage dans celui ci ajoute les autres dossiers demandés et les sous dossiers
puis dans chaque dossier acceder au proprieté et sharing pour mettre les acces etc. c'est plus facile de faire apd de la racines et modifier en parcourant. 
les permissions se transmettent generalement de dossier parent en fils





## plan general à suivre pour un cahier de charge style exam blanc
- preparer le server: nommer et attribuer ip statique et DNS pointant vers lui meme
	- 1er test: voir si server et client sont bien connectes en les ping
- installer ad ds avc le dns et creer la foret
- installer le dhcp puis authoriser dans l'ad (by enabling "complete dhcp configuration")
- configuration du dns:
	- zone inverse et enregistrement pointeur du serveur



## notes supp en rapport avc l'examen  blanc fait par claude

les etapes à suivre pour le dhcp apres que on a mis en place son scope est de definire les scope options avc tt ce qui est dns serv et routers etc, il semble que c'est possible à definir directement apres que le scope soit definit(on nous donne l'option de modifier les parametres de scope)
ensuite faut ajouter des classe et polices:
on defini en fonction de ce que on nous demande, ici on veut que les visiteurs soit connecté à un routeur à bas debit et le reste à haut debit, donc on definit 2 classes 'haut' et 'bas'
ensuite on determine les policies, on va laisser toutes les adresses dans cette policy, puis on va mettre le bon low bandwith routeur
ici il faut tester sur le client:
remettre le ip adressing comme dynamique et ensuite ipconfig /release et /renew.
pour verifier si les differentes classes fonctionnent il faut ipconfig /setclassid "Ethernet" *nom en ascii de la classe* 

ok pour le dns c'est simple, dans reverse lookup creer une nouvelle zone avc l'adresse ip de notre server dns et puis dans celui ci le pointer

pour un eventuel server web faut ajouter dans la partie forward lookup zone un hote en right cliquant le nom de notre entreprise.lan en y ajoutant web et notre adresse ip.  pour que on a un site web style www, faut ajouter un alias en suivant la mm procedure
ici faut tester: nslookup le site web et l'adresse du server dns 

dans une des consignes de claude est de:
9) Le service informatique doit pouvoir administrer le serveur à distance (bureau à distance), de façon sécurisée.
10) **[Bonus]** Les noms de l'entreprise doivent être protégés contre la falsification.

pour faire le 9:
on doit activer d'abord le rdp (ez) et cocher :
"require devices to use network level bla bla"

pour le 10:
aller juste dans la forward lookup zone, puis sign