# Situation 1
### Identification du problème

Après avoir lancer les serveurs avec -g et n'ayant pas remarqué d'erreurs lors du lancement
Pour m'assurer que tout fonctionne j'effectue en premier 3 commandes ping. ping 1.1.1.1, ping www.google.com et ping www.woodytoys.lab

### Collecte des symptômes

J'effectue donc après l'initialisation du serveur DHCP, du côté client un ip show addr pour voir si une adresse est bien distribuée.
Ensuite je commence les ping et je remarque directement que le ping www.google.com ne fonctionne pas, ce qui est symptomatique d'un resolver mal configuré

![Capture d’écran 2024-11-28 172104](https://github.com/user-attachments/assets/e96b1159-b15e-4625-b200-2e397016beb0)

Liste des outils : ping, ip add show

### Description du problème 

Le problème se trouve dans le resolver, et en ouvrant le fichier named.conf on remarque directement dans allow-recursion une ip mal configurée, 192.168.1.0

![Capture d’écran 2024-11-28 173059](https://github.com/user-attachments/assets/2ab6b691-a808-4bef-a18a-d79164914ec4)

### Proposition de solution 

Pour régler ce problème il suffit de configurer la bonne addresse ip, soit 192.168.0.0, voici une capture qui permet de constater que le changement permet de vérifier mes 3 pings

![Capture d’écran 2024-11-28 173233](https://github.com/user-attachments/assets/6f07866c-2230-43e1-b779-81a7df0ea504)

# Situation 2
### Identification du problème

Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

### Collecte des symptômes

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output

Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ...

### Description du problème 

Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 

### Proposition de solution 

Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 


# Situation 3
### Identification du problème

Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  

### Collecte des symptômes

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
Donnez un screenshot de l'output obtenu 
Indiquez ce que vous déduisez de cet output

Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ...

### Description du problème 

Où se trouve l'erreur?   
Quel est le lien entre les symptômes et cette erreur? 

### Proposition de solution 

Que faire pour régler le problème? 
Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 
