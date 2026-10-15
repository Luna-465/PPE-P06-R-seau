Projet 4 — Diagnostic d’une panne réseau

Relier les équipement avec des liens
![Capture d'écran 2026-10-15 092106](https://hackmd.io/_uploads/Bky50WCoMe.png)
Reliez les avec le "Add a link" qui se trouve en bas à gauche.

Vérification activation
![Capture d'écran 2026-10-15 101917](https://hackmd.io/_uploads/HJ0q0WAjzx.png)
Vérifiez bien les équipements sont allumés pour pouvoir accéder à la console.

Attribution IP/masque, vérification et test ping PC1, PC2, R1:
![Capture d'écran 2026-10-15 102545](https://hackmd.io/_uploads/B1RsCZ0jfx.png)
PC1:
Choisissez une IP et un masque en écrivant par exemple sur la console: 192.168.1.10/24. Le /24 correspond au masque.

Puis vous allez vérifiez que le PC1 communique avec le PC2. Test: Réussi!!!

![Capture d'écran 2026-10-15 102700](https://hackmd.io/_uploads/SkjhRbCoGe.png)
PC2:
Choisissez une IP et un masque en écrivant par exemple sur la console: 192.168.1.20/24. Le /24 correspond au masque.

Puis vous allez vérifiez que le PC2 communique avec le PC1. Test: Réussi!!!

![Capture d'écran 2026-10-15 112119](https://hackmd.io/_uploads/SknvjfRsMx.png)
R1:
Choissisez une IP et masque en écrivant dans la console du routeur ceci:
enable: pour être en mode privilégié.
conf t: confiuration de l'ordinateur.
interface f0/0: choix de l'interface qu'on veut configurer.
ip address 192.168.1.1 255.255.255.0: sert à configurer votre IP et le masque.
no shutdown: sert à garder la configuration.
end: à sortir du mode configuration.
show ip interface brief: sert à voir les interface et si elles sont des adresses IP et si elle sont activé se qui est le cas de l'interface FastEthernet0/0.

Simulation d'une panne
![Capture d'écran 2026-10-15 113539](https://hackmd.io/_uploads/HyUiCGRiMx.png)
Pour la simulation nous allons désactivée le l'interface en écrivant dans la console:
enable
conf t
interface f0/0: interface choisis.
shutdown: sert à désactiver l'interface que vous avez choisis.
end 

L'utilisateur va signaler qu'il n'a plus accès au réseau. 

Diagnostics

Vérifiez bien que vous que les câbles soit biens liées avec l'équipement et que ce soit bien allumés.
Résultat: Les cables sont biens liées avec l'équipement et sont bien allumé avec une interface.

Vérifiez que le PC1 & PC2 communique avec le routeur en écrivant l'adresse IP du routeur sur leurs consoles.
![image](https://hackmd.io/_uploads/rk0q-7Cofx.png)
Ecrivez dans la console du PC1 l'IP du R1: ping 192.168.1.1
Résultat: échec
![Capture d'écran 2026-10-15 113527](https://hackmd.io/_uploads/rk6AWQ0oGl.png)
Pareil écrivez dans la console du PC2: ping 192.168.1.1
Résultat: échec

On peut donc constater que le soucis viens bien du routeur.

Rendez-vous dans la console du Routeur (R1) pour voir si le 

Ensuite écrivez sur la console "show ip interface brief" il vous montrera les interfaces si elles sont activées et leurs IP.
![Capture d'écran 2026-10-15 132446](https://hackmd.io/_uploads/HJeS_4CiGe.png)
Ecrivez dans la console du routeur R1: 
show ip interface brief: va vous servir à voir si l'interface est l'interface à laquel il doit être liée est bien activée.
Résultat: L'interface FastEthernet0/0 n'est pas activée.

Résolution du problème:
![Capture d'écran 2026-10-15 134234](https://hackmd.io/_uploads/SynA2V0jfl.png)
Pour résoudre ce problème vous devez réactiver l'inteface pour cela écrivez dans la console:
conf t
interface f0/0
no shutdown: sert à activée l'interface.
end: sert à sortir de la configuration.

Ensuite réecrivez "show ip interface brief" pour voir si l'interface f0/0 est bien activée.
Résultat: Réussite!!! L'interface est bien réactivée.

Vérification communication PC1 & PC2: 
![image](https://hackmd.io/_uploads/SyMTa4Aizx.png)
Ecrivez dans la console du PC1 l'adresse IP du Routeur:
ping 192.168.1.1
Résultat: Réussite!!! Le PC1 communique bien avec le R1.

![Capture d'écran 2026-10-15 134749](https://hackmd.io/_uploads/ry206E0jMe.png)
Pareil écrivez dans la console du PC2 l'adresse IP du Routeur:
ping 192.168.1.1
Résultat: Réussite!!! Le PC2 communique bien avec le R1.

Rapport d'intervention

Context: Un utilisateur n'arrive pas accéder au réseau.

Diagnostics: 
Couche 1:
Je regarde bien que l'équipement est bien branché et qu'ils sont bien allumés. 
Constatation: Ils sont bien connectés entre eux.

Couche 2:
Je regarde que les liens qui relient les équipement sont bien actifse et qu'ils sont bien branché au bon port.
Constatations: Ils sotn bien actis et ils sont bien liées au bon ports.

Couche 3:
Donc je regarde dans les consoles des PCs qu'ils communiquent bien avec le Routeur. Je regarde aussi que l'interface du routeur est bien activée.
Constatation: Les PC1&2 n'arrive pas communiquer avec le Routeur et l'interface f0/0 n'est pas activée.

Résolution: J'ai réalisée les commandes suivantes dans la console du routeur:
conf t
interface f0/0
no shutdown: pour réactiver l'interface.
end 

Ensuite, je vérifie toujours dans la console du R1, j'écris "show ip interface brief" pour voir si l'interface est bien activée.
Résultat: Réussite, elle est bien activée.

J'ai vérifiée aussi dans les consoles PC1&2 avec l'adresse IP du routeur pour voir si ils communiquent bien entre eux.
Constatation: Réussite, les PC1&2 communiquent bien avec le R1.