Projet 5 — Conception réseau complète pour une PME multi-sites

Schéma sur GNS3
![Capture d'écran 2026-10-16 151139](https://hackmd.io/_uploads/HyQsMj1nGg.png)
Nous aurons besoin de deux routeur Cisco, Deux Ethernet switch et de 4 vPC

Plan d'adressage global
.
Equipement  Adresse IP     Passerelle 
R1-LAN:     192.168.10.1   x 
R1-WAN:     10.0.0.1       -
PC1:        192.168.10.10  192.168.10.1
PC2:        192.168.10.11  192.168.10.1

R2-LAN      192.168.20.1   -
R2-WAN      10.0.0.2       -
PC3         192.168.20.10  192.168.20.1
PC4         192.168.20.11  192.168.20.1

Masque LAN  255.255.255.0
Masque WAN  255.255.255.252


Configuration R1
![Capture d'écran 2026-10-16 103922](https://hackmd.io/_uploads/B1jCfDk3fe.png)
Ecrivez dans la console du Routeur 1:
enable: commande pour passer en mode privilégié.
conf t: commande pour configurer le Routeur.
interface f0/0: choix de l'interface et configuration de celle-ci.
ip address 192.168.10.1 255.255.255.0: IP pour l'interface (LAN).
no shutdown: sert à activé l'interface
exit
interface g1/0
ip address 10.0.0.1 255.255.255.252: IP et masque pour l'interface (WAN)
no shutdown
exit
ip route 192.168.20.0 255.255.255.0 10.0.0.2: cette commande sert à créer une route vers le R2
end
write memory

Configuration R2
![Capture d'écran 2026-10-16 104523](https://hackmd.io/_uploads/HJcV4DknGe.png)
Ecrivez dans la console du Routeur 2:
enable
conf t
interface f0/0: interface choisit pour le LAN
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
interface g1/0: Interface pour le WAN
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1: cette commande sert à créer une route vers le R1
end
write memory

Configuration PC 1
![Capture d'écran 2026-10-16 105300](https://hackmd.io/_uploads/rknSUPJ3fg.png)
Ecrivez dans la console du PC1:
ip 192.168.10.10 255.255.255.0 192.168.10.1
Cette commande servira à attribuer une adresse IP. Elle serivra aussi pour configurer les autres PC.

Configuration PC 2
![Capture d'écran 2026-10-16 105419](https://hackmd.io/_uploads/BkALLw13Gx.png)
Ecrivez dans la console du PC2:
ip 192.168.10.11 255.255.255.0 192.168.10.1

Configuration PC3
![Capture d'écran 2026-10-16 105635](https://hackmd.io/_uploads/HJ3A8DJ3zl.png)
Ecrivez dans la console du PC3:
ip 192.168.20.10 255.255.255.0 192.168.20.1

Configuration PC 4
![Capture d'écran 2026-10-16 105837](https://hackmd.io/_uploads/B1zLwPJnze.png)
Ecrivez dans la console du PC4:
ip 192.168.20.11 255.255.255.0 192.168.20.1

Ping R2 depuis R1
![Capture d'écran 2026-10-16 111927](https://hackmd.io/_uploads/r1AB3Dkhzl.png)
Pour vérifier que le R1 et le R2 communique bien entre eux ainsi que les 2 sites écrivez dans la console du R1 l'ip de l'interface g1/0:
ping 10.0.0.2

Ping de la passerelle du PC1 depuis le PC1 & Ping du PC3&4 depuis le PC1
![Capture d'écran 2026-10-16 112415](https://hackmd.io/_uploads/HkJhpPk3fl.png)
Pour voir l'interconnexion entre les deux sites. Rendez-vous dans la console du PC1 et écrivez: ping 192.168.10.1 (il s'agit de la passerelle du PC1).

ping 192.168.20.10 (il s'agit de l'adresse IP du PC3 qui vous indiquera si les deux sites communique bien entres eux).

ping 192.168.20.11 (il s'agit de l'IP du PC4, il montrera aussi si les deux sites communiquent bien).

Rapport de justification

J'ai décider de choisir une architecture qui possède 2 PC pour chaque site et connectée avec des routeurs.
Il permet de séparer les deux sites et de faciliter la gestion du trafic réseau. Les routeurs servent de passerelle pour son propre réseau local. Il assure aussi que les paquets arrive bien vers les autres réseaux. 
Les routes statqiues sont mieux car c'est nous même qui les configurons. Elles servent à indiquer un chemin pour qu'il accède au deuxième site.
Pour les routeurs j'ai choisi Cisco car ce sont les plus efficace. 
