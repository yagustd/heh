# WINDOWS 2026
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
