# RESAUX: revisions examen theorie jan 

# RESEAUX AVANCE

## corriger une route statique vers un mauvais reseau
R2(config)# no ip route 192.168.1.0 255.255.255.0 10.0.0.1
R2(config)# ip route 192.168.10.0 255.255.255.0 10.0.0.1
on a ici une correction de route mal configuré, de structure:
R2(config)# no ip route <mauvais réseau> <masque> <next-hop>
R2(config)# ip route <bon réseau> <masque> <next-hop> où le next hop est l'adresse ip du prochain hop
## notes slides 3 à 24
### couche 2 vs couche 3

- si on est dans la couche 2 (ethernet), les adresses mac changent mais les adresses ip restent les memes mais ce qui compte c'est l'adresse mac et les table de arp qui permettent de savoir vers quel device faut envoyer le datagramme (revoir la difference entre un table arp et commutation)

- si on est dans la couche 3 (ip), il faut pas que l'adresse ip ne change sourtout pas car c'est grace à ca que on sait vers ou le package doit etre envoyé, les routeurs possedent une table de routage selon laquelle, en fonction de l'adresse ip destination que le header ip a, on peut determiner quelle interface envoyer le package pour qu'il s'approche de sa destination

### timeline
- un routeur recoit une trame(l'enveloppe)
- desencapsulation pour obtenir le paquet

[ MAC dest | MAC source | [ IP source | IP dest | données ] | FCS ]
  └──────────────────────── trame ──────────────────────────────┘
                          └──────── paquet ───────────────┘
- le routeur decremente le ttl (time to live) qui permet de savoir l'age de un paquet dans un reseau, si il est à 0 on le drop. ce mechanisme aide à se debarasser de paquets perdus dans le reseau
- si le ttl > 0, le routeur regarde l'adresse ip dest du paquet et va consulter sa table de routage pour etablir vers qui faire le next hop.
- le routeur va ensuite remettre l'enveloppe (reconstruire une trame), pour l'adresse mac source il met la mac de son interface de sortie (un routeur possede plusieurs mac en fonction de l'interface) et adresse mac destination celle du device qui se 
 à l'interface qu'il a choisi pour le next hop. cette info se trouve dans la table de arp qui va coupler adresse ip avc adresse mac, et si jamais cette table est vide (possible car on reinitialise), on utilise le protocole arp ou le routeur qui veut peupler sa table va broadcast à tlmd, et en lui repondant avc une trame qui possede une adresse mac source il sait definir l'adresse mac à l'interface de sortie.

### table de routage
dans une table de routage on a differents maniere de decrire diffentes routes:
- route directement connectée
- route statique
- route dynamique 
- interface de route locale
*comment determiner un chemin?* 
comme dit avant avc la timeline, un routeur regarde sa table de routage pour determiner vers ou envoyer.
on a 3 possiblités:
- correspondance direct: le reseau est connecté directement (yay), donc le paquet est transferé direct à sa destination
- correspondance avc un reseau distant: le routeur transfere à un autre routeur
- aucune correspondance: si pas de route par defaut definie (souvent c'est vers internet que on redirige) le paquet est abandonné (rip) et le routeur envoie un message du protocole icmp 
*comment selectioner la MEILLEURE route?*
selon le protocol employé on a diff type de calcul pour determiner les metrique (metrique = valeur quantitative rep une mesure selon la distance ou le cout vers un reseau donné)
regles d'or: 
- meilleure route est celle avc la valeur de metrique plus faible
- meilleure correspondance dans la table de routage est celle qui est avc le longest prefix match 
*comment determiner l'inteface de sortie?*
on utulise encore une fois la table de routage, à chaque adresse ip entrée on a une interface de sortie qui lui corresponds
parfois une recherche recursive est faite, dans l'exemple du cours c'est en 2 etapes car la premiere correspondance ct pour aller vers le next hop est pas l'interface de sortie, donc le reseau fait à nouveau une recherche dans sa table

la table de routage contient:
- des reseaux connectés direct
- des routes statique config manuellement
- qlq protocols de routages
mais donc comment vraiment choisir la meilleure route? AD (administrative distance) celle ci definit lla preference d'une source de routage à une autre qui va de 0 à 255, plus c'est faible et plus c'est favorisé

dans une table de routage à les lettres disent comment le routeur a appris la route:
C: reseau directement connecté => AD= 0
L: ip de l'interface elle meme => AD = 0
S: route statique, config manuellement => 1
D: EIGRP (attention: D n'est PAS "direct") => AD = 90
O: OSPF => AD = 110
R: RIP => AD = 120
 *comment lire une ligne de table de routage*

 R    172.16.5.16/28   [120/3]   via 10.0.0.14
│         │             │  │           └ next-hop
│         │             │  └ métrique (ici 3 sauts)
│         │             └ distance administrative
│         └ réseau de destination
└ appris par RIP
 btw eigrp = distance vector routing protocol (eq recurrance bellman)
 ospf = link state routing protocol (dijkstra algo)

 ## petit exo de table avc claude

 

```
R1# show ip route
S*   0.0.0.0/0 [1/0] via 10.0.0.2
O    172.16.0.0/16 [110/20] via 10.0.0.6
S    172.16.5.0/24 [1/0] via 10.0.0.10
R    172.16.5.16/28 [120/3] via 10.0.0.14
C    10.0.0.0/30 is directly connected, Gi0/0
C    10.0.0.4/30 is directly connected, Gi0/1
C    10.0.0.8/30 is directly connected, Gi0/2
C    10.0.0.12/30 is directly connected, Gi0/3
```
Un paquet pour 172.16.5.30 arrive sur R1 avec un TTL de 2.

### a) interface de sortie, TTL, IP cherchée dans la table ARP ?
**ma reponse:** on a le prefix matching plus long qui est 172.16.5.16/28 via 10.0.0.14. enfaite c'est la ou la recherche recursive a lieu, au debut lorsque on regarde dans la RT on a que le prochain hop, et quand on cherche une 2eme fois on a l'interface de sortie qui corresponds au prochain hop et vu que 10.0.0.14 fait partie du sous reseau de 10.0.0.12/30, on passera par Gi0/3. le ttl se reduit de 1

**correction:**
- 10.0.0.14 = IP du next hop, PAS une interface
- IP cherchée en ARP = next hop (10.0.0.14), pas le destinataire: ARP est un broadcast et ne traverse pas les routeurs
- destination distante => ARP pour le next hop / destination directement connectée => ARP pour le destinataire

**ma remarque:** vu que on dit que le reseau destination est à 3 hops le ttl va se finir avant que on arrive à destination
=> correct: TTL 2 -> 1 sur R1, puis 0 sur le routeur suivant, qui jette le paquet et previent la source par ICMP

### b) "la route statique /24 a une AD de 1, donc c'est elle qui devrait etre utilisée", vrai ?
**ma reponse:** non car ce n'est pas le prefixe plus long

**correction:** au moment d'envoyer le paquet, l'AD n'intervient plus du tout, elle a servi avant, à remplir la table

### c) OSPF apprend aussi 172.16.5.16/28 via 10.0.0.6, qu'est-ce qui change ?
**ma reponse:** O    172.16.5.16/28 [110/...] via 10.0.0.6

**correction:**
- meme reseau + meme masque => l'AD departage: 110 < 120, OSPF gagne
- la ligne R est REMPLACÉE, on ne garde pas les deux (elle revient si OSPF perd la route)
- next hop = 10.0.0.6, dans 10.0.0.4/30 => sortie par Gi0/1
- la metrique ne se recopie pas: RIP = nombre de sauts, OSPF = cout basé sur la bande passante

### A RETENIR
- AD = qui ENTRE dans la table
- prefixe le plus long = qui SERT pour ce paquet
- si jamais il y a un conflit (mm reseau et masque), l'entree avc l'ad plus grande est degagée


## resumé de plusieurs reseaux en 1 seul
si il sont assez similaires 
(par exemple:
10.4.72.0/24
10.4.76.0/24
10.4.81.0/24
10.4.90.0/24  )
ce que on va faire c'est de reecrire en binaires l'adresse et regarder jusqu'où il sont similaires et en determiner le masque apd de la.

pour les parties diff on a:
72 = 010|01000
76 = 010|01100
81 = 010|10001
90 = 010|11010

donc si on garde que cette partie commune on aura:
10.4.0100000.0 qui corresponds à 10.4.64.0/19

## risques de panne
*que-est ce qu'il peut causer une perte de connectivité?* 
- interface desactivée
- un fournisseur de service perds une connexion
- liason saturée
- mal config (rip admin)
*comment depanner?*
- simple ping
- trace route
- show ip route
- show ip interface brief
- show cdp neighbours detail
## config route de secour
- route statique flottante: route statique config avc un ad plus elevé que la route principale -> cad lorsque le choix de route est fait elle n'est pas la priviliegié si la principale est dispo rentre en jeu que si la principale est dead (rip)
- route de secours: route statique flottantz inseré dans la RT lorsque la route principale est indispo, utilisé en cas de panné pour mantenir le trafic sans intervention manuelle
## quand utiliser de routes statique?
- dans des petit reseaux qui possedent qlq routeurs et qui n'est pas sujet à bcp de changements
- pour une meilleure secu
- pour les reseau extremité: lorsque le routeur de sortie n'as que un seul point de sortie vers d'autre reseau
- pour definir une route par defaut

# ACCESS CONTROL LIST (ACL)
une acl est composé de ace (acces control entry) qui comprends des criteres corresondants au contenu de l'entete du paquet et instruction de permit or deny ou log du paquet
acl lue sequentiellement -> l'ordre compte, la derniere instruction est un deny, si 0 correspondances alors paquet jete
### routeurs et switch
- un seul acl par interface, sens et protocol
- par defaut pas de acl config donc tt le trafic est autorisé
### pq utiliser des acl?
- filtrage du trafic
- qos : meilleures perf du reseau
- nat
*2 types de acl*
- standard: autorise/ refuse sur base de addr ip source(filtre couche 3 seul)
- entendue: filtre niveau de la couche 3 et 4
### filtrage trafic
sur les paquets entrants: acl appliquée avant redirection vers la bonne interface de sortie
sur les sortant: redirigées vers la bonne interface puis traité par acl sortants
regle de base: acl standard placeé le plus pres de la destination et acl etendue le plus proche de source du trafic à filtrer
### id d'un acl
- numeroté: pour les petit reseaux et plage varie selon acl standard ( 1-99 et 1300-1999) ou etendue ( 1-99 et 1300-1999)
- nommées: pour id la fonction d'une acl, plus simple l'ajout ou supp de instructions
en ipv6 on a que des acl nommé
### genmask
chaine de 32 bits utilisé par routeurs pour trouver une correspondance à l'adresse ipv4
comment le trouver?  255.255.255.255 xor masque sous reseau
debut+genmask= fin plage des adresses de la regle
### comment creer une acl 
numeoté : acces-list {numéro} {permit|deny|remark (10caractères max)} {host|source|any}[log]
exemple: access-list 12 permit 192.168.1.0 0.0.0.255 

nommée: ip access-list [ standard | extended ] Name
[permit | deny | remark] {host | source [source-wildcard] | any } [ log ]

remarque une fois que m'acl est crée il faut l'associer à une interface et specifier si c'est un filtrage entrant ou sortant par ip acces-group {acces-list-number|name} {in|out}

