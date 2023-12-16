Léon de Ryckel 15/12/2023 2TL2
# Scénario 1
Problème: Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

# Collecte des symptômes/Outils utilisé
- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa) et allumer toutes les machines
- ***ping***: La commande ping sert à vérifier la connectivité réseau entre deux hôtes du meme réseau ou non. Etant donné que l'employe se plaint de ne plus avoir accès au site on va essayer si on peut se connecter avec un ping depuis la machine client sur l'url www.formation.lab. 
<br><img width="718" alt="Capture d’écran 2023-12-15 à 21 05 41" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/3d0f8a09-af0d-42a9-9b58-f38e3770301f">
<br> On voit bien que ca marche parfaitement.Comme on pouvait s'y attendre, le problème ne réside donc pas dans la connectivité entre le poste client et le serveur.
- ***links:*** links permet d'ouvrir un site en lui donnant son url. On va donc faire un links depuis le poste client links http://www.formation.lab pour voir si une page web veut bien s'ouvrir mais en imaginant bien que ce ne sera pas le cas car il n'y aurait donc pas de problème ehe :)
<br><img width="470" alt="Capture d’écran 2023-12-15 à 21 12 23" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/d9dd4d12-2862-4f42-ad1d-ab2b26f92890">
<br> Comme on pouvait s'y attendre, links ne marche pas sur le site interne et nous dit que la connexion est refusé.

- ***Wireshark:*** Wireshark permet d'analyser les différents paquets envoyer sur une interface réseau. Pour aller plus loin, on va analyser ce qu'il se passe sur le www quand on fait le links ci dessus. 
<br><img width="1364" alt="Capture d’écran 2023-12-15 à 21 36 20" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/25dfc530-95fb-4c6c-8e12-25ff7b1e3b8c">
<br> Ici, on voit les requêtes tcp où le poste client essaye d'ouvrir la connexion et on voit directement les flags RST/ACK. Ces flags sont utilisés pour fermer une connexion de manière abrupte et envoyé depuis la machine www (192.168.0.4)

- ***www:*** On va donc lancer apache sur la machine www avec apache2ctl start et voir ce qu'il se passe
<br><img width="490" alt="Capture d’écran 2023-12-15 à 21 22 12" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/031c3586-d63e-407f-b714-443b1ca1d831">
<br> Le lancement d'apache ne fonctionne pas et nous retourne qu'il y a un problème dans la config.
<br> On va donc aller voir dans les fichiers de configuration pour voir ou se trouve le problème. On voit directement que le dossier mods-enabled n'existe pas.


### Description du problème 1
- Suite aux diagnostics ci dessus, on peut voir que le problème est que le serveur apache ne peut pas se lancer à cause au fait qu'il manque le dossier mods-enabled alors que celui-ci contient des modules essentiel à apache, apache2 ne peut donc pas se lancer.

### Résolution du problème 1
- Pour résoudre ce premier problème, on va créer le répertoire mods-enabled et on va avec entrer les commandes a2enmod mpm_prefork,
a2enmod authz_core, a2enmod dir, a2enmod mime pour charger les modules nécessaire.


### Collecte des symptômes/Outils utilisé du problème 2
- Après avoir fait les modifications ci-dessus, on va lancer le serveur apache2 qui se lance sans problème cette fois-ci et on va réessayer de faire un links sur http://www.formation.lab
<br><img width="470" alt="Capture d’écran 2023-12-15 à 21 12 23" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/d9dd4d12-2862-4f42-ad1d-ab2b26f92890">
<br> On voit que ca ne marche toujours pas, la connexion est refusé de nouveau. 

-***Netstat:*** On va donc faire un netstat -a sur la machine www pour voir ce qu'il s'y passe. La commande netstat -a est utilisée pour afficher tous les sockets en écoute ainsi que toutes les connexions établies sur le serveur. Cette commande va nous permettre aussi de voir sur quel port apache écoute.
<br><img width="710" alt="Capture d’écran 2023-12-16 à 19 02 05" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/e1ec5b67-a17e-4f6a-a131-4760a2230b60">
<br> On voit bien qu'il y a un problème car apache n'écoute pas sur http (port 80) mais sur http-alt (port 8080). Le links ne peut donc pas marcher car il utilise le protocole http (port 80 par défaut), protocole sur lequel apache n'écoute pas.
<br> On va vérifier cela en allant dans le fichier de configuration /etc/apache2/apache2.conf
<br><img width="487" alt="Capture d’écran 2023-12-16 à 19 23 21" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/58af2949-efdd-414c-8faa-ee4901f77cb1">
<br>On voit que c'est le port 8080 qui est inscrit ce qui confirme bien la réponse du netstat -a

### Description du problème 2
Après avoir régler les problèmes pour qu'apache puisse se lancer, on se rend compte que le links ne marche toujours pas. Suite aux nouveau diagnostic ci-dessus, on se rend compte qu'apache n'écoute pas sur le port 80 mais sur un autre port, le links ne peut donc pas marcher quand on fait un http://www.formation.lab car il va utiliser le protocole http utilise le port 80 par défaut.

### Résolution du probème 2
- Pour régler cela on va donc aller modifier le fichier de configuration apache2.conf . On va changer le 8080 par 80 
<br><img width="479" alt="Capture d’écran 2023-12-16 à 19 23 39" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/4faa7049-f29f-474c-a17b-0ecace589e32">
- On va ensuite refaire un links http://www.formation.lab et on voit que désormais la page s'ouvre bien avec un message de confirmation!
<br><img width="709" alt="Capture d’écran 2023-12-16 à 19 24 20" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/f250815c-168c-47e2-ac44-789050dcc250">


# Scénario 2
- Problème: La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?

### Collecte des symptômes/Outils utilisé
- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa) et le serveur apache sur la machine www. Tout se passe sans problème

-***Links:*** Pour vérifier le problème décrit ci dessus, on va faire un links http://www.formation.lab/index.html et on voit que ca marche sans problème on arrive bien sur la page. Par contre, quand on fait seulement un links http://www.formation.lab on tombe sur cette erreur:
<br><img width="729" alt="Capture d’écran 2023-12-16 à 21 46 01" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/5af301e6-29d0-49a7-ae7a-dc1510c0bed0">
<br> On nous dit que l'url n'a pas été trouvé sur le serveur.

-***Wireshark:*** On va donc utiliser wireshark qui permet de voir en détail les erreurs qu'il y a avec des paquets.
<br><img width="838" alt="Capture d’écran 2023-12-16 à 21 58 35" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/824fd5e9-dafa-4a96-af91-239f0a26c0bd">
<br> On voit dans le paquet http que le serveur ne trouve pas l'adresse et nous renvoie la page html de l'erreur 404

### Description du problème
- Le problème se situe donc dans le fait que quand on tape l'adresse http://www.formation.lab , le serveur ne nous renvoie pas par défaut vers la page index.html . Le serveur apache n'est pas configuré pour rediriger la requête vers cette page par défaut.

### Résolution du problème

- On va maintenant aller voir le chemin du fichier index.html qui est var/www/html/index.html et on va aller modifier le fichier apache2.conf pour qu'il renvoie vers cette adresse là meme quand on précise pas le /index.html . On va rajouter ces 5 dernières ligne pour que cela fonctionne. 
<br><img width="468" alt="Capture d’écran 2023-12-16 à 22 10 32" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/f752cfed-1798-41c3-aeb6-6d7676efe108">
<br>

- Ensuite on va faire un links http://www.formation.lab et on peut voir que ca marche avec succès.
<br><img width="713" alt="Capture d’écran 2023-12-16 à 22 11 17" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/545b4ee6-8242-4409-a80f-e64a8a03f71d">
- Petite confirmation avec wireshark. Le paquet http venant du serveur nous dit que tout est ok (status code 200)
<br><img width="682" alt="Capture d’écran 2023-12-16 à 22 12 28" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/749828d1-7a27-4f39-828d-ed0ebb4a284f">