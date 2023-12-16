Léon de Ryckel 15/12/2023 2TL2
# Scénario 1
Problème: Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

# Collecte des symptômes/Outils utilisé
- On va d'abord activer le dhcp pour que le poste client puisse avoir une adresse ip et ensuite on va activer les services dns (résolveur et soa) et allumer toutes les machines
- ***ping***: La commande ping sert à vérifier la connectivité réseau entre deux hôtes du meme réseau ou non. Etant donné que l'employe se plaint de ne plus avoir accès au site on va essayer si on peut se connecter avec un ping depuis la machine client sur l'url www.formation.lab. 
<br><img width="718" alt="Capture d’écran 2023-12-15 à 21 05 41" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/3d0f8a09-af0d-42a9-9b58-f38e3770301f">
<br> On voit bien que ca marche parfaitement.Comme on pouvait s'y attendre, le problème ne réside donc pas dans la connectivité entre le poste client et le serveur.
- ***links:*** links permet d'ouvrir un site en lui donnant son url. On va donc faire un links depuis le poste client http://www.formation.lab pour voir si une page web veut bien s'ouvrir mais en imaginant bien que ce ne sera pas le cas ehe ce serait trop beau et il n'y aurait donc pas de problème.
<br><img width="470" alt="Capture d’écran 2023-12-15 à 21 12 23" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/d9dd4d12-2862-4f42-ad1d-ab2b26f92890">
<br> Comme on pouvait s'y attendre, links ne marche pas sur le site interne et nous dit que la connexion est refusé.

- ***Wireshark:*** Pour aller plus loin, on va analyser ce qu'il se passe sur le www quand on fait le links ci dessus. 
<br><img width="1364" alt="Capture d’écran 2023-12-15 à 21 36 20" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/25dfc530-95fb-4c6c-8e12-25ff7b1e3b8c">
<br> Ici, on voit les requetes tcp ou le poste client essaye d'ouvrir la connexion et on voit directement les flags RST/ACK. Ces flags sont utilisés pour fermer une connexion de manière abrupte et envoyé depuis la machine www (192.168.0.4)

- ***www:*** On va donc lancer apache sur la machine www avec apache2ctl start et voir ce qu'il se passe
<br><img width="490" alt="Capture d’écran 2023-12-15 à 21 22 12" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/031c3586-d63e-407f-b714-443b1ca1d831">
<br> Le lancement d'apache ne fonctionne pas et nous retourne qu'il y a un problème dans la config.
<br> On va donc aller voir dans les fichiers de configuration pour voir ou se trouve le problème. Premièrement, on voit que le dossier mods-enabled n'existe pas.
<br> Ensuite on voit que apache écoute sur le port 8080
<br><img width="547" alt="Capture d’écran 2023-12-16 à 15 25 52" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/8e9d88ed-6f9b-45d8-8f39-22d4bdb4de92">
<br> Ce port n'est pas vraiment adapté à la façon dont on veut utiliser apache. Normalement on utilise le port 80 pour utiliser http par défaut et ne pas avoir à préciser le port quand on entre l'url depuis un poste.


### Description du problème 1
- Suite aux diagnostics ci desssus, on peut voir que le premier est que le dossiers mods-enabled n'existe pas alors que celui-ci contient les modules d'apache, apache2 ne peut donc pas se lancer.
- On peut voir aussi que le fichier apache2.conf n'est pas configurer de la bonne manière, le port précisé n'est pas correct.



### Résolution du probème 1
- Pour résoudre ce premier problème, on va créer le répertoire mods-enabled et on va avec entrer les commandes a2enmod mpm_prefork,
a2enmod authz_core, a2enmod dir, a2enmod mime pour charger les modules nécessaire.
<br><img width="525" alt="Capture d’écran 2023-12-15 à 22 58 11" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/eb63141d-9831-4b86-97ac-6c17cecd4ffa">
- Ensuite, On va modifier le fichier apache2.conf et changer le port 8080 en port 80 pour pouvoir utiliser le protocle http par défaut.
<br><img width="717" alt="Capture d’écran 2023-12-16 à 15 32 58" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/fbaacf00-f595-42e8-8755-0aa297bdb169">

### Collecte des symptômes/Outils utilisé du problème 2
- Après avoir fait les modifications ci-dessus, on va lancer le serveur apache2 qui se lance sans problème cette fois-ci et on va réessayer de faire un links sur http://www.formation.lab
<br><img width="470" alt="Capture d’écran 2023-12-15 à 21 12 23" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/d9dd4d12-2862-4f42-ad1d-ab2b26f92890">
<br> On voit que ca ne marche toujours pas, la connexion est refusé de nouveau. 

-***Netstat:*** On va donc faire un netstat -a sur la machine www pour voir ce qu'il s'y passe. La commande netstat -a est utilisée pour afficher tous les sockets en écoute ainsi que toutes les connexions établies sur le serveur. Cette commande va nous permettre aussi de voir sur quel port apache écoute.
 <br><img width="710" alt="Capture d’écran 2023-12-16 à 19 02 05" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/e1ec5b67-a17e-4f6a-a131-4760a2230b60">
<br> On voit bien qu'il y a un problème car apache n'écoute pas sur http ( port 80) mais sur http-alt (port 8080). Le links ne peut donc pas march
<img width="487" alt="Capture d’écran 2023-12-16 à 19 23 21" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/58af2949-efdd-414c-8faa-ee4901f77cb1">
er car avec http on va utiliser le port 80 par défaut sur lequel apache n'écoute donc pas. 

### Description du problème 2
Après avoir régler les problèmes pour qu'apache puisse se lancer, on se rend compte que le links ne marche toujours pas. Suite aux nouveau diagnostic ci-dessus, on se rend compte qu'apache n'écoute pas sur le port 80 mais sur un autre port le links ne peut donc pas marcher quand on fait un http://formation.lab car il va utiliser le port 80 par défaut.

### Résolution du probème 2

<img width="479" alt="Capture d’écran 2023-12-16 à 19 23 39" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/4faa7049-f29f-474c-a17b-0ecace589e32">

<img width="709" alt="Capture d’écran 2023-12-16 à 19 24 20" src="https://github.com/leonderyckel/Troubleshooting-web/assets/147375760/f250815c-168c-47e2-ac44-789050dcc250">



# Scénario 2
- Problème: La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?