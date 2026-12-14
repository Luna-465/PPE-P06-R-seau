P06 — Route statique et route par défaut

Tâche 1:

Pour ce projet vous devez prendre 3 routeur (indiquer avec la flêche verte), un des routeurs serivra en tant que réseau simulé. Deux switch (indiquer avec la flèche jaune) et 2 VPCS. Relier avec des câbles de liaison (indiquer avec la flèche rouge).
![image](https://hackmd.io/_uploads/S1Ncct40zg.png)


Plan d'adressage:
![image](https://hackmd.io/_uploads/By2p-oNAzl.png)

R1 configuration:
![Capture d'écran 2026-11-12 132947](https://hackmd.io/_uploads/BJV4OuQ0Ml.png)
enable: mode privilégié
conf t: mode configuration
hostname: choix du nom 

![Capture d'écran 2026-11-12 133504](https://hackmd.io/_uploads/SJeHdd7CMg.png)
interface f0/0:
ip address:
no shutdown:
exit:
interface g1/0:

R2:
![Capture d'écran 2026-11-12 134057](https://hackmd.io/_uploads/ByqSOOmRMl.png)

R3:
![Capture d'écran 2026-11-12 134533](https://hackmd.io/_uploads/BJSLOu7CGe.png)

R1:
![Capture d'écran 2026-11-12 135112](https://hackmd.io/_uploads/rkWvOOmAze.png)
Mettez-vous en mode privilégié et configuration et écrivez "ip route 192.168.30.0 255.255.255.0 10.0.12.2":
end:
show ip route:

![Capture d'écran 2026-11-12 135524](https://hackmd.io/_uploads/SyyFddXRze.png)
Mettez-vous en mode privilégié et configuration. Puis écrivez : ip route 192.168.10.0 255.255.255.0 10.0.12.1:
ip route 192.168.30.0 255.255.255.0 10.0.23.2:

![Capture d'écran 2026-11-12 135544](https://hackmd.io/_uploads/HJctO_mRMe.png)
show ip route: va vous servir à montrer les routes et à vérifier qu'elle soit bien enregistrer.

R3:
![Capture d'écran 2026-11-12 135823](https://hackmd.io/_uploads/Syq9dOXCfe.png)


![Capture d'écran 2026-11-12 135958](https://hackmd.io/_uploads/SJxDsu_70fg.png)


R1:
![Capture d'écran 2026-11-12 140408](https://hackmd.io/_uploads/SkGhOu70Ml.png)
Mettez-vous en mode priviligié et configuration. Puis ajouter une route: ip route 0.0.0.0 0.0.0.0 10.0.12.2


![Capture d'écran 2026-11-12 140550](https://hackmd.io/_uploads/S1pauumCGx.png)
Ecrivez "show ip route" pour vérifier que votre route est bien enregistrer.

PC1:
![Capture d'écran 2026-11-12 140954](https://hackmd.io/_uploads/H13R__Q0Me.png)
ip 192.168.10.10/24 192.168.10.1:

PC2:
![Capture d'écran 2026-11-12 141104](https://hackmd.io/_uploads/S1IkKOX0zg.png)
ip 192.168.30.10/24 192.168.10.1:

PC1:
![Capture d'écran 2026-11-12 141339](https://hackmd.io/_uploads/rymetdm0Gl.png)
ping 192.168.10.1:

![Capture d'écran 2026-11-12 141434](https://hackmd.io/_uploads/SkCgt_QAGe.png)
ping 10.0.12.2:

![Capture d'écran 2026-11-12 152624](https://hackmd.io/_uploads/rk6WKO7Afg.png)
Mettez-vous en mode privilégié et configuration

![Capture d'écran 2026-11-12 152847](https://hackmd.io/_uploads/S1_fYd7Rzx.png)
ping 192.168.10.1:
ping 10.0.12.2:
ping 192.168.30.10:

![Capture d'écran 2026-11-12 182620](https://hackmd.io/_uploads/ry47KOmRfe.png)
traceroute ip 192.168.30.10:

![Capture d'écran 2026-11-12 182824](https://hackmd.io/_uploads/S17EKOXCfx.png)


![Capture d'écran 2026-11-12 183051](https://hackmd.io/_uploads/HkxSF_QRfl.png)
show ip route: sert à montrer la route qu'on a créer.

![Capture d'écran 2026-11-12 183146](https://hackmd.io/_uploads/HysrtuQAGx.png)
copy : Sert à copier des fichiers d'un emplacement vers un autre.
running-config : Il s'agit de la configuration en cours d'exécution. Si on éteins ou redémarres l'équipement, tous ce qui à été configuré sera effacé(RAM).
startup-config : il s'agit du fichier de configuration qui enregistré en mémoire permanente.
