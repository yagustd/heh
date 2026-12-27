# RESAUX: revisions examen theorie jan


# RESEAUX AVANCE

## corriger une route statique vers un mauvais reseau

```
R2(config)# no ip route 192.168.1.0 255.255.255.0 10.0.0.1
R2(config)# ip route 192.168.10.0 255.255.255.0 10.0.0.1
```

on a ici une correction de route mal configuré, de structure:

```
R2(config)# no ip route <mauvais réseau> <masque> <next-hop>
R2(config)# ip route <bon réseau> <masque> <next-hop>
```

où le next hop est l'adresse ip du prochain hop


## notes slides 3 à 24

### couche 2 vs couche 3

- si on est dans la couche 2 (ethernet),
  les adresses mac changent mais les adresses ip restent les memes
  mais ce qui compte c'est l'adresse mac et les table de arp
  qui permettent de savoir vers quel device faut envoyer le datagramme
  (revoir la difference entre un table arp et commutation)

- si on est dans la couche 3 (ip),
  il faut pas que l'adresse ip ne change sourtout pas
  car c'est grace à ca que on sait vers ou le package doit etre envoyé,
  les routeurs possedent une table de routage selon laquelle,
  en fonction de l'adresse ip destination que le header ip a,
  on peut determiner quelle interface envoyer le package
  pour qu'il s'approche de sa destination

### timeline

- un routeur recoit une trame(l'enveloppe)

- desencapsulation pour obtenir le paquet

```
[ MAC dest | MAC source | [ IP source | IP dest | données ] | FCS ]
  └──────────────────────── trame ──────────────────────────────┘
                          └──────── paquet ───────────────┘
```

- le routeur decremente le ttl (time to live)
  qui permet de savoir l'age de un paquet dans un reseau,
  si il est à 0 on le drop.
  ce mechanisme aide à se debarasser de paquets perdus dans le reseau

- si le ttl > 0, le routeur regarde l'adresse ip dest du paquet
  et va consulter sa table de routage pour etablir vers qui faire le next hop.

- le routeur va ensuite remettre l'enveloppe (reconstruire une trame),
  pour l'adresse mac source il met la mac de son interface de sortie
  (un routeur possede plusieurs mac en fonction de l'interface)
  et adresse mac destination celle du device qui se
  à l'interface qu'il a choisi pour le next hop.

  cette info se trouve dans la table de arp
  qui va coupler adresse ip avc adresse mac,
  et si jamais cette table est vide (possible car on reinitialise),
  on utilise le protocole arp ou le routeur qui veut peupler sa table
  va broadcast à tlmd, et en lui repondant avc une trame
  qui possede une adresse mac source
  il sait definir l'adresse mac à l'interface de sortie.

### table de routage

dans une table de routage on a differents maniere de decrire diffentes routes:

- route directement connectée
- route statique
- route dynamique
- interface de route locale

#### comment determiner un chemin?

comme dit avant avc la timeline,
un routeur regarde sa table de routage pour determiner vers ou envoyer.

on a 3 possiblités:

- correspondance direct: le reseau est connecté directement (yay),
  donc le paquet est transferé direct à sa destination

- correspondance avc un reseau distant: le routeur transfere à un autre routeur

- aucune correspondance: si pas de route par defaut definie
  (souvent c'est vers internet que on redirige)
  le paquet est abandonné (rip)
  et le routeur envoie un message du protocole icmp

#### comment selectioner la MEILLEURE route?

selon le protocol employé on a diff type de calcul pour determiner les metrique
(metrique = valeur quantitative rep une mesure
selon la distance ou le cout vers un reseau donné)

regles d'or:

- meilleure route est celle avc la valeur de metrique plus faible
- meilleure correspondance dans la table de routage
  est celle qui est avc le longest prefix match

#### comment determiner l'inteface de sortie?

on utulise encore une fois la table de routage,
à chaque adresse ip entrée on a une interface de sortie qui lui corresponds

parfois une recherche recursive est faite,
dans l'exemple du cours c'est en 2 etapes
car la premiere correspondance ct pour aller vers le next hop
est pas l'interface de sortie,
donc le reseau fait à nouveau une recherche dans sa table

la table de routage contient:

- des reseaux connectés direct
- des routes statique config manuellement
- qlq protocols de routages

mais donc comment vraiment choisir la meilleure route?
AD (administrative distance)
celle ci definit lla preference d'une source de routage à une autre
qui va de 0 à 255, plus c'est faible et plus c'est favorisé

dans une table de routage à les lettres disent comment le routeur a appris la route:

- C: reseau directement connecté => AD= 0
- L: ip de l'interface elle meme => AD = 0
- S: route statique, config manuellement => 1
- D: EIGRP (attention: D n'est PAS "direct") => AD = 90
- O: OSPF => AD = 110
- R: RIP => AD = 120

#### comment lire une ligne de table de routage

```
R    172.16.5.16/28   [120/3]   via 10.0.0.14
│         │             │  │           └ next-hop
│         │             │  └ métrique (ici 3 sauts)
│         │             └ distance administrative
│         └ réseau de destination
└ appris par RIP
```

- btw eigrp = distance vector routing protocol (eq recurrance bellman)
- ospf = link state routing protocol (dijkstra algo)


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

**ma reponse:**
on a le prefix matching plus long qui est 172.16.5.16/28 via 10.0.0.14.
enfaite c'est la ou la recherche recursive a lieu,
au debut lorsque on regarde dans la RT on a que le prochain hop,
et quand on cherche une 2eme fois on a l'interface de sortie
qui corresponds au prochain hop
et vu que 10.0.0.14 fait partie du sous reseau de 10.0.0.12/30,
on passera par Gi0/3. le ttl se reduit de 1

**correction:**

- 10.0.0.14 = IP du next hop, PAS une interface

- IP cherchée en ARP = next hop (10.0.0.14), pas le destinataire:
  ARP est un broadcast et ne traverse pas les routeurs

- destination distante => ARP pour le next hop /
  destination directement connectée => ARP pour le destinataire

**ma remarque:**
vu que on dit que le reseau destination est à 3 hops
le ttl va se finir avant que on arrive à destination

=> correct: TTL 2 -> 1 sur R1, puis 0 sur le routeur suivant,
qui jette le paquet et previent la source par ICMP

### b) "la route statique /24 a une AD de 1, donc c'est elle qui devrait etre utilisée", vrai ?

**ma reponse:** non car ce n'est pas le prefixe plus long

**correction:**
au moment d'envoyer le paquet, l'AD n'intervient plus du tout,
elle a servi avant, à remplir la table

### c) OSPF apprend aussi 172.16.5.16/28 via 10.0.0.6, qu'est-ce qui change ?

**ma reponse:** `O    172.16.5.16/28 [110/...] via 10.0.0.6`

**correction:**

- meme reseau + meme masque => l'AD departage: 110 < 120, OSPF gagne

- la ligne R est REMPLACÉE, on ne garde pas les deux
  (elle revient si OSPF perd la route)

- next hop = 10.0.0.6, dans 10.0.0.4/30 => sortie par Gi0/1

- la metrique ne se recopie pas:
  RIP = nombre de sauts, OSPF = cout basé sur la bande passante

### A RETENIR

- AD = qui ENTRE dans la table
- prefixe le plus long = qui SERT pour ce paquet
- si jamais il y a un conflit (mm reseau et masque),
  l'entree avc l'ad plus grande est degagée


## resumé de plusieurs reseaux en 1 seul

si il sont assez similaires
(par exemple:

```
10.4.72.0/24
10.4.76.0/24
10.4.81.0/24
10.4.90.0/24  )
```

ce que on va faire c'est de reecrire en binaires l'adresse
et regarder jusqu'où il sont similaires
et en determiner le masque apd de la.

pour les parties diff on a:

```
72 = 010|01000
76 = 010|01100
81 = 010|10001
90 = 010|11010
```

donc si on garde que cette partie commune on aura:

10.4.0100000.0 qui corresponds à 10.4.64.0/19


## risques de panne

#### que-est ce qu'il peut causer une perte de connectivité?

- interface desactivée
- un fournisseur de service perds une connexion
- liason saturée
- mal config (rip admin)

#### comment depanner?

- simple ping
- trace route
- `show ip route`
- `show ip interface brief`
- `show cdp neighbours detail`


## config route de secour

- route statique flottante:
  route statique config avc un ad plus elevé que la route principale
  -> cad lorsque le choix de route est fait elle n'est pas la priviliegié
  si la principale est dispo
  rentre en jeu que si la principale est dead (rip)

- route de secours:
  route statique flottantz inseré dans la RT
  lorsque la route principale est indispo,
  utilisé en cas de panné pour mantenir le trafic sans intervention manuelle


## quand utiliser de routes statique?

- dans des petit reseaux qui possedent qlq routeurs
  et qui n'est pas sujet à bcp de changements
- pour une meilleure secu
- pour les reseau extremité: lorsque le routeur de sortie
  n'as que un seul point de sortie vers d'autre reseau
- pour definir une route par defaut


# ACCESS CONTROL LIST (ACL)

une acl est composé de ace (acces control entry)
qui comprends des criteres corresondants au contenu de l'entete du paquet
et instruction de permit or deny ou log du paquet

acl lue sequentiellement -> l'ordre compte,
la derniere instruction est un deny,
si 0 correspondances alors paquet jete

**UNE ACL EST UNE LISTE ET ECE UNE ENTREE, UNE ACL POSSEDE UN NUMERO QUE LES ACE UTILISENT**

## routeurs et switch

- un seul acl par interface, sens et protocol
- par defaut pas de acl config donc tt le trafic est autorisé

## pq utiliser des acl?

- filtrage du trafic
- qos : meilleures perf du reseau
- nat

#### 2 types de acl

- standard: autorise/ refuse sur base de addr ip source(filtre couche 3 seul)
- entendue: filtre niveau de la couche 3 et 4

## filtrage trafic

- sur les paquets entrants:
  acl appliquée avant redirection vers la bonne interface de sortie

- sur les sortant:
  redirigées vers la bonne interface puis traité par acl sortants

- regle de base:
  acl standard placeé le plus pres de la destination
  et acl etendue le plus proche de source du trafic à filtrer

## id d'un acl

- numeroté: pour les petit reseaux et plage varie selon
  acl standard ( 1-99 et 1300-1999)
  ou etendue ( 1-99 et 1300-1999)

- nommées: pour id la fonction d'une acl,
  plus simple l'ajout ou supp de instructions

en ipv6 on a que des acl nommé

## genmask

chaine de 32 bits utilisé par routeurs
pour trouver une correspondance à l'adresse ipv4

comment le trouver?  255.255.255.255 xor masque sous reseau

debut+genmask= fin plage des adresses de la regle

## comment creer une acl

numeoté :

```
acces-list {numéro} {permit|deny|remark (10caractères max)} {host|source|any}[log]
```

exemple:

```
access-list 12 permit 192.168.1.0 0.0.0.255
```

nommée:

```
ip access-list [ standard | extended ] Name
[permit | deny | remark] {host | source [source-wildcard] | any } [ log ]
```

remarque une fois que m'acl est crée il faut l'associer à une interface
et specifier si c'est un filtrage entrant ou sortant par

```
ip acces-group {acces-list-number|name} {in|out}
```

- 443 -> port https
- 80 -> port http
- 22 -> ssh
- 53 -> dns


## exo claude revisions acl + corrections

```
Compta 192.168.20.0/24 ── Gi0/0 [R1] Gi0/2 ── RH 172.16.9.0/24
Ventes 192.168.30.0/24 ── Gi0/1      Gi0/3 ── Internet
```

### EXO 1:

```
access-list 15 permit 10.8.16.0 0.0.7.255
```

Plage couverte ? Sort de 10.8.23.200 et de 10.8.24.1 ?

> ma reponse: de 10.8.16.0 jusqu'à 10.8.23.255
> car on compare avc le 0.0.7.255 et c'est un xor.
> le premier paquet est accepté car dans la plage mais le 2eme non

### EXO 2:

Ventes ne doit pas accéder à RH, tout le reste doit fonctionner.

```
access-list 25 deny 192.168.30.0 0.0.0.255
interface Gi0/1
 ip access-group 25 in
```

Problème: Ventes n'a plus accès à rien. Erreurs + commandes ?

> ma reponse: il faut aussi le access list 30 allow all,
> pour que le flux puisse circulerr
> et ensuite la mauvaise commande à ete mise pour l'interface.
> enfaite d'abord allow all, puis le deny
> et ensuite interface gi0/1 ip access-groupe 25 out

### EXO 3:

ACL 130, appliquée sur Gi0/2 out

```
10 permit tcp 192.168.20.0 0.0.0.255 host 172.16.9.10 eq 22
20 deny   tcp any host 172.16.9.10 eq 22
30 deny   ip  192.168.30.0 0.0.0.255 172.16.9.0 0.0.0.255
40 permit ip any any
```

a) 192.168.20.7 -> 172.16.9.10 SSH

> allow par 10

b) 192.168.30.4 -> 172.16.9.10 SSH

> deny par 20
> (en gros il y a que les ventes qui peuvent se connecter en ssh par la regle 10)

c) 192.168.30.4 -> 172.16.9.50 HTTPS

> deny (il y aucune regle pour le https)

d) 8.8.8.8 -> 172.16.9.10 HTTPS

> et pareil pour le d


## correction + justification

### EXO 2:

ce qu'il fallait ajouter est une nouvelle entree dans l'acl 25 qui permettait tout:

```
access-list 25 permit any
```

puis à l'interface Gi0/1 enelver l'entrée ,
car ct noté `ip access-group 25 in`
et in = des que le paquet rentre dans le router
cad que pour tout ce qui est dans 192.168.30.0/24 elle jette,
l'acl ne sait pas si il allais vers rh ou internet donc rh perd tout.

ce qu'il fallait noter est plutot:

- `interface Gi0/2`
- `ip access-group 25 out` ,
  comme ca l'acl verifie que les acl qui vont vers rh.

aussi pas oublier de permit any juste apres le deny deja noté
car sinon on tombe dans un implicit deny
qui va nous faire perdres les autres paquets
qui ne sont pas concernées par le deny de ventes vers rh.

donc la bonne configuration est: (on devrait l'ecrire exactement comme ca irl)

```
access-list 25 permit any        (après le deny)
interface Gi0/1
 no ip access-group 25 in
interface Gi0/2
 ip access-group 25 out
```

### EXO 3:

lorsque on ecrit:

```
30 deny   ip  192.168.30.0 0.0.0.255 172.16.9.0 0.0.0.255
```

cela signifie que tout les protocols ip
des adresses 192.168.30.0 à 192.168.30.255 sont bloqué
(tcp, udp, icmp->cela comprends donc https, ssh)
pour toutes adresse de 172.16.9.0 à 172.16.9.255

donc

c) 192.168.30.4 -> 172.16.9.50 HTTPS -> bloqué par 30

d) 8.8.8.8 -> 172.16.9.10 HTTPS -> authorisé par 40 permit ip any any

# VLAN (virtual local area network)
## generalitées
### quel est leur role? 
- segmenter logiquement les reseaux en regrouppant les equippement dans des vlan iid de leur emplacement physique
--> creation des domaines de diffusion logiques donc les trames de broadcast se diffusent à l'interieur d'un vlan specifique
### fonctionnement
trunk = liason poit à point entre 2 equipement reseau qui transportent le trafic de plusieurs vlan au mm temps
norme 802.1q = norme utilisé par le port trunks
### types
- vlan par defaut= vlan 1 cree par defaut sur tout les switch 
- vlan données= vlan utilié pour segmenter le trafic de donnée d'utilisateurs
- vlan natif = vlan affecté par defaut aux ports trunks pour trafic sans etiquette -> sert pour placer les trames qui transitent sans etiquette
- vlan de gestion = utilisé pour gerer les switch à distance en utilisant ssh ou telnet
- vlan voip= vlan specifique au trafic voix sur ip, garantit la priorité et qualité du services
### etiquetage des paquets (802.1q)
dans un reseau vlan chaque trame ethernet contient une etiquette vlan sur les trunks (uniquement) avc 4 octecs dans l'entet ethernet, ce que cette etiquette nous donne comme info: type, priorité d'utilisateur, cfi (canonical format indicator) et id de vlan (pour savoir à quelle vlan le paquet appartient)

## confiuration d'une vlan
c'est stocké dans un fichier vlan.dat
la configuration se fait en 3 etapes: creeation de la vlan, mise en port des pc et puis faire passer entre les switch
```
 PC Compta            PC Ventes            PC Compta            PC Ventes
 VLAN 10              VLAN 20              VLAN 10              VLAN 20
    |                    |                    |                    |
  Fa0/1                Fa0/2                Fa0/1                Fa0/2
  access 10            access 20            access 10            access 20
+----------------------------+            +----------------------------+
|            SW1             |            |            SW2             |
+----------------------------+            +----------------------------+
              |                                         |
            Gi0/1 =========== TRUNK 802.1Q =========== Gi0/1
                      VLAN 10, 20, 99 (natif = 99)
```
1) creer les vlans (sur chaque switch)

SW1(config)# vlan 10
SW1(config-vlan)# name Compta
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name Ventes
SW1(config-vlan)# vlan 99
SW1(config-vlan)# name Natif

2) portes vers les pc: mode access, un seul vlan

SW1(config)# interface Fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
(si ct une vlan voix :  switchport voice vlan ID_vlan )

3) lient entre les switch (mode trunk, plusieurs vlan)

SW1(config)# interface Gi0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20,99

le but du trunk c'est de pouvoir transporter plusieurs vlan à travers une mm interface, mais comment savoir à quelle vlan une trame appartient? grace aux etiquettes dans le header de la trame

à quoi servent  switchport trunk native vlan 99 et 
switchport trunk allowed vlan 10,20,99

la commande switchport trunk allowed vlan 10,20,99 permet de savoir qui a le droit de passer par le trunk (si on oublie de config tlmd passe)
et la commande switchport trunk native vlan 99 permet de savoir qui passe sans etiquette (un seul vlan) (si on oublie de config c'est le vlan 1 par defaut)
le vlan 99 se trouve dans les 2 car etre sans etiquette != permis
par question de securité ne pas laisser le vlan 1 comme vlan natif, faut choisir un vlan sans utilisateur egal des 2 cotés du trunk car sinon une trame peut changer de vlan en traversant

## protocols liés au vlan

### DTP (dynamic truncl protocol) : mode obtenu entre deux switchs
protocol qui permet de negocier si un port switch devrait operer comme un trunk et quelle norme 802.1Q utiliser

| Côté A \ Côté B | auto   | desirable | trunk  | access |
|-----------------|--------|-----------|--------|--------|
| **auto**        | access | trunk     | trunk  | access |
| **desirable**   | trunk  | trunk     | trunk  | access |
| **trunk**       | trunk  | trunk     | trunk  | ERREUR |
| **access**      | access | access    | ERREUR | access |

ERREUR = limited connectivity (trunk en face d'un access)

- auto + auto = access (personne ne demande)
- access + n'importe quoi = access, sauf trunk = ERREUR
- tout le reste = trunk

**modes et ce que ils veulent dire**
access = jamais je serai un trunk !! >:(
trunk = je suis tjrs un trunk :D
dynamic desirable = je veux un trunk, can u daddy plz? ^3^
dynamic auto = ok kitten, si tu demandes je le serais mais je te ne demanderais pas de l'etre ᕦ(ò_óˇ)ᕤ

#### cmt ca focntionne
- trame non etiquetée: le port est en mode trunk (resultat de la negotiation entre les 2 switchs) alors la trame est associé au vlan natif si c'est en mode acces -> va dans le vlan du port
- trame etiquetée: si en mode trunk -> vers mm trunk avc la mm etiquette
                   si en mode access -> rejeté

### VTP: vlan trunking protocol

#### à quoi ca sert?
imaginons on a 20 switch et on veut rajouter vlan 30, vtp nous evite de taper à la main 20 fois (pour chaque switch):
SW1(config)# vlan 30
SW1(config-vlan)# name skibidi

mais comment? vtp nous permet de creer sur un seul switch et les autres recopients, il ne cree pas de trunks il va juste copier la liste des vlan et ses messages passent par des trunks
#### modes vtp
- server(par defaut): il cree la vlan et annouce. Il applique ce qu'il recoit. utiliser pour creer, modifier et supprimer des vlan
- client: il applique ce qu'il recoit, il cree ni modifie pas des vlan 
- transparent: participe pas au vtp, il transmet sans appliquer les annonces
#### numero de revision
cela permet de savoir à quelle version de la liste on est, elle augmente de 1 à chaque modification donc on tient compte que du plus recent changement i.e. le plus grand -> **attention** tjrs reinitialiser un switch avant de le brancher au reseau car il pourrait avoir un numero de revision(de son ancien reseau) plus elevé que celui du vrai reseau actuel et les switches vont copier sa liste (rip)
les annonces sont faite toute les 5 min et à chaque changement.
#### pour que le vtp marche
- mm domaine, mdp et version
- un trunk entre les switchs
- des vlans
vtp mode client
vtp domain HEH
vtp password secret
show vtp status      ! mode, domaine, révision
show vtp password
 **attention à l'ordre!** la creation est gere par le vtp mais vu qu'il utilise des trunks por envoyer ses messages il faut d'abord set up les liens entre les switch en trunk avant que vtp cree le vlan.
exemple: 
PC — SW1 (serveur VTP) — trunk — SW2 (client) — PC

etape 0: à l'installation au debut
- trunk entre sw2 et sw1
- vtp bien configuré
- sw1 en server et sw2 en client
AJOUT VLAN 30 

etape 1:
creer le vlan sur le switch server
SW1(config)# vlan 30
SW1(config-vlan)# name RH

etape 2: vtp detecte un changent donc une annonce est envoié par sw1 par le trunk et sw2 ajoute vlan 30 à sa liste

etape 3: verifier que vlan 30 est bien dans la liste de sw2
SW2# show vlan brief

etape 4: autoriser vlan30 sur les trunk des 2 cotées
SW1(config)# interface fa0/1
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99

etape 5: mettre les ports des pc dans un vlan 30 sur chaque switch
SW2(config)# interface fa0/5
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 30

## securité des vlans
### attaques possibles
les attaques se basent sur des config des port dynamique auto et des ports trunk qui ont acces à tous les vlan
- attaque d'usurpation d'un switch: se faire passer pour un switch et negocier un trunk 
- attaque double tagging: inserer une etiquette masque dans la trame, pour qu'il soit transfere vers le vlan du pirate 
### securisation et bonnes pratiques
- vlan natif devrait pas etre celui par defaut 1
- desactivation des ports inutilisé
- separer trafic de gestion et user
- Désactivation de la négociation automatique DTP et modification des modes des ports commutateur


### Exo VLAN 1 : DTP + VTP

Lien SW1 Gi0/1 <-> SW2 Gi0/1
- PC-A : SW1, Fa0/5, 192.168.30.11/24
- PC-B : SW2, Fa0/7, 192.168.30.12/24

**Problème :** PC-A ne ping pas PC-B. Tous les câbles sont up.
Le VLAN 30 vient d'être créé sur SW1, mais il n'apparaît pas sur SW2.
Mot de passe et version VTP identiques.

SW1# show vtp status
Operating Mode     : Server
Domain Name        : HEH
Config Revision    : 4

SW2# show vtp status
Operating Mode     : Client
Domain Name        : HEH
Config Revision    : 3

SW1# show interfaces gi0/1 switchport
Administrative Mode: dynamic auto
Operational Mode: static access

SW2# show interfaces gi0/1 switchport
Administrative Mode: dynamic auto
Operational Mode: static access

(petite note: admin mode = commande tapé/ par defaut
              operational mode = ce que le port est vraiment apres negociation avc le port en face

SW2# show running-config interface fa0/7
 switchport mode access
 switchport access vlan 30

**a) Quelle est la cause de départ ?**
-> les 2 switchs sont en mode dynamic auto donc ils sont un trunk que si on leur demande mais il ne demandent pas

**b) Pourquoi SW2 n'a-t-il pas le VLAN 30 ?**
-> car sa version de config est 1 de moins, cad il n'as pas eu l'annonce que vlan 30 a ete ajouté. CORRECTION: pas de trunk donc pas d'annonce vtp qui se propage

**c) Le technicien tape `vlan 30` sur SW2. Que se passe-t-il ?**
-> il n'aura pas le droit de l'ajouter car c'est un switch client

**d) Écris la correction.**
-> d'abord je enleverai le vlan de sw1, dans tt les cas ca va rien changer car l'annonce ne se propagera pas, pui je mettrais en place les trunks mais j'ai oublié les commande pour, mais je mettrais sw1 dynamic auto et sw2 en dynamique desiarable pour que un trunk soit fait, là j'ajoute le vlan 30 sur sw1 et grace à vtp l'annonce se propage et le sw2 mets à jour sa liste et voila normalments ils devraient se ping

correction, idee est bonne mais vaut mieux mettre les 2 en mode trunk et pas supprimer le vlan30, apres avoir mis en place le trunk l'annonce se propagera

