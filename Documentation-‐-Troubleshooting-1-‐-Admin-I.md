# Situation 1
### Identification du problème

Après avoir lancer les serveurs avec -g et n'ayant pas remarqué d'erreurs lors du lancement
Pour m'assurer que tout fonctionne j'effectue en premier 4 commandes, ping et dig. ping 1.1.1.1, ping www.google.com et ping www.woodytoys.lab et dig -x 192.168.0.3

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

J'ai à nouveau fait les 4 pings précédemment dit et j'ai directement trouvé le problème lors du ping www.woodytoys.lab

### Collecte des symptômes

J'ai donc fait sur une machine client ping www.woodytoys.lab

![Capture d’écran 2024-11-28 174636](https://github.com/user-attachments/assets/847d6cbc-01a7-4935-8067-55f73e4fa829)

J'en déduis directement un problème avec l'environnement du SOA, soit il n'est pas joignable par le resolver soit il a un problème dans sa configuration

Liste des outils : ping, netstat -nltpu, ps -A

### Description du problème 

Il y a **deux ** erreurs dans cette situation
La première est dans le resolver, il n'y avait pas la commande forward only, qui dicte qu'il doit utiliser uniquement ses forwarders indiqué

![Capture d’écran 2024-11-28 181540](https://github.com/user-attachments/assets/c584205d-0f75-4afc-86fe-7e7f9756af8a)

La seconde erreur est dans le SOA en effet en faisant netstat -nltpu on remarque qu'il n'y a pas les 192.168..

![Capture d’écran 2024-11-28 175408](https://github.com/user-attachments/assets/2f2fb858-0446-47d9-abda-363f0408fb2b)

### Proposition de solution 

Enfin pour résoudre ses problèmes il s'agit simplement d'ajouter forward only; pour résoudre la première erreur, quant à la seconde il suffit d'inscrire 192.168.0.0/24; dans le champ listen-on ou alors plus simple utilisé Any comment ceci : listen-on { any; };

![Capture d’écran 2024-11-28 181445](https://github.com/user-attachments/assets/c31e522b-2ef4-41cb-9de3-609e495aed67)

On voit désormais que répond correctement

# Situation 3
### Identification du problème

Du point de vue de l'utilisateur il ne peux pas joindre la zone local de l'entreprise, soit woodytoys.lab, j'ai encore utiliser les 4 commandes et j'ai réaliser que dig -x et ping www.wooytoys.lab n'était pas fonctionnel

### Collecte des symptômes

J'utilise le client direction il ne peux pas joindre woodytoys.lab, ni faire une requête dns inverse, ce qui est symptomatique d'un SOA non joignable ou que le reverse et le SOA est mal configuré

![Capture d’écran 2024-11-28 183352](https://github.com/user-attachments/assets/0b676111-186d-4941-a5d0-2bbb08e636f1)

dig -x 192.168.0.3 n'est pas visible mais il ne retrouve pas le SOA en 192.168.0.3

Liste des outils : ping, ip a, dig

### Description du problème 

Le problème est que le SOA n'est pas joignable, le problème est donc entre le resolver et le SOA ou alors le SOA est mal configuré dans ses zones.
Dans ce cas ci le resolver n'avait pas ses zones et donc ne joignait pas le SOA

![Capture d’écran 2024-11-28 183920](https://github.com/user-attachments/assets/050ef045-9ffb-451d-b644-8f64a9f2135b)

le resolver ne possédait pas ce qui est surligné en bleu

### Proposition de solution 

Pour résoudre ce problème il suffit simplement de configurer les zones, la zones woodytoys.lab et le reverse (screenshot au dessus)
Une fois les zones configurées voici ce qu'on obtient

![Capture d’écran 2024-11-28 183824](https://github.com/user-attachments/assets/6a5571e2-1a63-4845-9090-dd84a25535f5)

