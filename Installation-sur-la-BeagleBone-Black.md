# Installation sur la BeagleBone Black
Cette page décrit l'installation du code sur la BeagleBone Black avec Debian 9.x. Pour d'autres systèmes d'exploitation, les étapes sont similaires mais des adaptations sont nécéssaires.

## Installer Debian 9.X

_Cette partie tente de résumer la documentation officielle présente [ici](https://beagleboard.org/getting-started)._

Télécharger l'image de debian sur [https://beagleboard.org/latest-images](https://beagleboard.org/latest-images). Prendre la version IoT pour éviter l'installation d'interface graphique.

Mettre l'image sur la carte SD à l'aide d'[Etcher](https://www.balena.io/etcher/) par exemple.

Placer la carte dans la BeagleBone, et la brancher pour l'allumer !

**Note :** il est possible d'installer une image configurée avec ROS directement, voir ici : [https://elinux.org/Beagleboard:BeagleBoneBlack_Debian](https://elinux.org/Beagleboard:BeagleBoneBlack_Debian#ROS_.28ROS_Melodic_Morenia.29_-_Weekly). L'utilisation de cette image évite probablement l'étape _Installer ROS_ mais n'a pas été utilisée ici.

### Se connecter à la carte
Il est possible de se connecter à la carte à l'aide d'un cable USB (sur le port à coté du port ethernet). Un disque "BeagleBone Getting Started" devient alors disponible.

Pour se connecter en SSH il faut s'assurer que notre addresse ip est bien configurée sur la connection USB : `ip = 192.168.7.1 et masque = 255.255.255.252`, par défaut cette addresse est donnée par la beagle.

Il est alors possible d'interagir avec la beagle à l'addresse 192.168.7.2. Les identifiants SSH par défaut sont:
* username : debian
* password : temppwd

### Accèder à internet

_Pour un tutoriel complet et imagé sous windows, voir [ici](https://www.digikey.com/en/maker/blogs/how-to-connect-a-beaglebone-black-to-the-internet-using-usb)_

Sous Windows, il faut configurer un partage de connection depuis une autre interface vers l'interface USB. Cela peut se faire depuis les connexions réseau du panneau de configuration (sous windows 10 : **modifier les options d'adaptateur** dans les paramètres réseau).
Pour ce faire faire un clic droit sur l'interface disposant d'une connexion internet, puis **Priopriétés** > **Partage** > **Autoriser d'autres utilisateurs du réseau à se connecter via la connexion de cet ordinateur**. Si l'option est présente, mettre la connexion réseau domestique sur l'interface USB (**Ethernet xxx** par défaut).

La beagle peut se connecter à internet avec un peu de configuration supplémentaire (valable jusqu'au reboot) : 
```sh
echo "nameserver 8.8.8.8" > /etc/resolv.conf
route add default gw 192.168.7.1
```

### Mettre à jour la beagle
Pour la suite, il est préférable d'avoir les paquets les plus à jour possible, pour mettre à jour les paquets on peut simplement faire :
```sh
sudo apt-get update
sudo apt-get upgrade
```

Il est aussi important de mettre à jour le **bootloader uboot**, pour ce faire on peut procéder aux commandes suivantes
```sh
# Mise à jour des scripts
cd /opt/scripts/tools/
git pull

# Mise à jour du bootloader
cd developers/
sudo ./update_bootloader.sh
```

## Installer ROS

Cette étape peut être passée pour une image contenant déjà ROS.

## Configurer le bus CAN
[https://www.thomas-wedemeyer.de/beaglebone-canbus-python.html](https://www.thomas-wedemeyer.de/beaglebone-canbus-python.html)

## Télécharger et compiler le code
Sur la beagle, il faut tout d'abord cloner le repo.
```sh
git clone https://github.com/RobotikUTT/Info-2019_BeagleBone_Black.git
cd Info-2019_BeagleBone_Black
```
Il peut être utile d'installer les dépendances requises pour le bon fonctionnement du code, le script d'installation devrait faire le travail : `./scripts/setup_debian.sh`

Une fois ceci fait, on peut compiler avec `catkin_make`.