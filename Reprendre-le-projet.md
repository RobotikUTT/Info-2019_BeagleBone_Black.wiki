Le projet est aujourd'hui arrivé à un stade avancé, et il serait difficile de modifier son comportement sans avoir une connaissance poussée du code. Cette section donne différents conseils sur les choses à apprendre, à faire pour réutiliser le robot l'année prochaine en fonction des besoins.

# Les bases indispensables
Certaines notions sont indispensables pour travailler efficacement sur le code haut niveau du robot, les voici.

## Linux / Bash
Système d'exploitation privilégié pour l'embarqué, des connaissance de bases sont nécessaire si vous voulez travailler sur des cartes ayant un *système d'exploitation* complet (ce n'est pas le cas pour les arduinos ou STM par exemple).

Bien évidemment, vous ne pourrez pas apprendre les bash en 3 jours, mais si vous voulez en savoir plus sur le sujet [cette vidéo de 7 heures 23 minutes et 52 secondes](https://www.youtube.com/watch?v=wBp0Rb-ZJak) devrait vous aider.

## Git
Git est un outil permettant de programme collaborativement. Si vous être seul sur le projet, vous avez un minimum de commandes à apprendre, à savoir :
- `git clone [url de projet github]` : télécharge le dépot dans le dossier actuel
- `git init` : crée un dépot
- `git add -A` : ajoute toutes les modifications dans le futur _commit_
- `git commit -m "message de commit"` : valide le _commit_ en local
- `git push` : envoie les modification sur le serveur
- `git pull` : récupère les modifications depuis le serveur

Bien évidemment, il serait utile de comprendre un petit peu le fonctionnement. Pour ce faire, les vidéos de [nos amis les indiens](https://www.youtube.com/watch?v=xAAmje1H9YM&list=PLeo1K3hjS3usJuxZZUBdjAcilgfQHkRzW) semblent un choix judicieux (il existe bien évidemment une floppée d'autres tutoriel, n'hésitez pas à taper `what is git?` ou `amazing git tutorial` sur google).

# Les bases moins indispensable
Ces notions sont à apprendre si vous avez l'envie de les utiliser, elles peuvent apporter beaucoup au projet si vous prenez le temps de vous y pencher.

## ROS
Ne vous attardez pas encore trop sur cette partie si vous ne savez pas encore exactement ce que vous voulez faire (voir les différents choix pour **Reprendre le projet**)

ROS est un écosystème qui permet de compartimenter un projet en noeuds, il apporte des outils de communication entre ces noeuds, qui peuvent être développés dans le langage de votre choix (principalement Python et C++).

L'apprentissage de ROS demande **beaucoup** de temps, surtout si vous débutez en développement, mais vous donnera des compétences en robotique incontournables.

### Prérequis
La carte actuelle (Beagle Bone Black) n'est pas suffisamment puissante pour mettre en oeuvre toutes les possibilités de **ROS 1**. En effet, la compilation des programmes en **C++** prends jusqu'a **20 minutes** pour un projet complet en C++. Pour le python, la compilation n'est évidemment pas un problème, mais si les programmes se multiplient, le lancement du code complet prends **2 minutes** du fait que plusieurs instance de python se lancent simultanément...

Pour utiliser ROS, il serait donc judicieux de :
- Investir dans une meilleure pour pouvoir compiler et lancer plus vite le code.
- Se renseigner sur l'utilisation de ROS 2, voir si les performances peuvent être meilleures sur la Beagle Bone.

### ROS 1 ou ROS 2
ROS2 est la nouvelle version de ROS, apportant de meilleures performances et un meilleur support pour différents systèmes d'exploitation (vous pourrez même rester sur votre **Windows** pour développer !).

Si vous souhaitez utilise l'ancien code avec ROS2, renseignez vous sur `ros1-bridge`.

Le gestionnaire de compilation n'est plus `catkin_make` mais `colcon`.


### Les choses à connaitre
Pour pouvoir commencer à travailler avec ROS, il faut connaitres quelques notions essentielles :
- Les noeuds
- Les messages, services et actions
- Les fichiers de manifest (pour ROS1 : `package.xml`, `CMakeLists.txt`) : ce sont les fichier nécessaire pour déclarer un noeud et dire ce qu'il faut compiler ou lancer

La [documentation en ligne sur le site officiel](https://www.ros.org/) est votre futur meilleur ami, mais n'hésitez pas à utiliser Google pour tout vos petits problèmes.

# Reprendre le projet
Maintenant que vous avez les bases ([enfin presque](https://www.youtube.com/watch?v=2bjk26RwjyU)), nous pouvons aborder le gros du problème : mais comment diable allez vous reprendre cette usine à gaz?

Plusieurs solutions s'offrent à vous (la 3ème va vous surprendre), nous allons en lister quelques unes. Les pours et les contres sont fait au début de chaque catégorie si vous n'avez pas le temps de tout lire.

## Repartir de zéro

### Les + et les -
Cette solution est à privilégier si vous voulez un maximum de liberté, vous pouvez programmer ce que vous voulez, dans le language que vous voulez, avec la structure que vous voulez. Les bugs et erreurs de conception du passé ne sont plus votre problème, mais vous devrez faire façe aux votres :)

### ROS ou pas ROS ?
Le projet actuel utilise ROS, mais si vous ne souhaitez pas conserver cette pratique, libre à vous !

Apprendre à utiliser ROS (et parfois juste l'installer) demande beaucoup de temps au début. En revanche, cela apporte beaucoup au niveau de la structure du code surtout si le travail est effectué en groupe car les **noeuds** permettent de travailler indépendamment sur différentes parties, et pouvoir les tester sans être obligé d'avoir l'ensemble du code fonctionnel.

## Utiliser le code actuel

### Les + et les -
Le code actuel permet déjà d'avoir un comportement relativement élaboré à partir du système d'**actions** mis en place, en revanche il présente des limites et demande d'apprendre à utiliser les actions.

En cas de besoin supplémentaire en terme de comportement ou juste pour corriger un éventuel bug, il risque d'être toutefois compliqué de se mettre dans le code sans avoir à comprendre le fonctionnement précis de chaque module.

En revanche, le gain de temps peut être énorme, et la souplesse de l'utilisation des actions peut donner un comportement décent sans trop d'effort, à condition que les actionneurs soient bien gérés.

### Développer le comportement
Pour développement le comportement en utilisant la base de code actuelle, il faut être capable de manipuler les notions suivantes :
- Le XML
- Les actions
- Les _performers_ (ou éxécuteurs) d'action
- Les frames pour le bus CAN

### Apporter des amélioration à la base de code
L'objectif du travail réalisé sur ce projet est de permettre la modularité totale du projet (qu'on puisse changer un noeud sans avoir à changer les autres). Ce principe est plus ou moins respecté à l'exceptions des librairies (args_lib, xml_class_parser, les actions).

Pour modifier un module, commencez par vous référer à son comportement attendu actuel ou tout simplement à son code. Une fois les modifications effectuées, n'oubliez pas de lancer les éventuels **tests unitaires** si ces derniers sont développés, il vous donneront un bonne indication pour savoir si le comportement précédent a été cassé ou non par vos modifications.
