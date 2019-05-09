
Cette page décrit l'installation du code sur la BeagleBone Black avec Ubuntu et ROS. Pour d'autres systèmes d'exploitation, les étapes sont similaires mais des adaptations sont nécéssaires.

Certaines parties du tutoriel peuvent ne plus être à jour compte tenu de l'évolution permanente des normes et logiciels. Ne pas hésiter à se renseigner si une étape échoue.

## Installer le système d'exploitation

_Cette section s'appuie sur [cet article](https://beagleboard.org/getting-started)._

- Télécharger une image IoT (sans interface graphique) d'Ubuntu avec ros sur [https://elinux.org/Beagleboard:BeagleBoneBlack_Debian](https://elinux.org/Beagleboard:BeagleBoneBlack_Debian#ROS_.28ROS_Melodic_Morenia.29_-_Weekly)
- Mettre l'image sur la carte SD à l'aide d'[Etcher](https://www.balena.io/etcher/) par exemple.
- Placer la carte SD dans la BeagleBone, et la brancher pour l'allumer !

**Note :** il est possible d'installer une [autre image Debian](https://beagleboard.org/latest-images) puis d'installer [ROS](http://wiki.ros.org/Installation/Debian) mais au jour de rédaction de cette page (09/05/2019) cela s'avère être une tache ardue.

### Se connecter à la carte
Il est possible de se connecter à la carte à l'aide d'un câble USB (sur le port à coté du port Ethernet).

La carte agit alors comme une clef USB et fournisseur réseau (on peut accéder à un disque avec des pages web d'aide et un réseau Ethernet est créé).

Pour se connecter en SSH il faut s'assurer que notre adresse IP est bien configurée sur la connexion USB : `ip = 192.168.7.1 et masque = 255.255.255.252`, par défaut cette adresse est donnée par la beagle.

Il est alors possible d'interagir avec la beagle à l’adresse 192.168.7.2. Les identifiants SSH par défaut sont:
* **nom d'utilisateur :** beagle (*debian* ou *ubuntu* pour des images alternatives, se référer à la documentation)
* **mot de passe :** temppwd

### Accèder à internet

_Pour un tutoriel complet et imagé sous Windows, voir [ici](https://www.digikey.com/en/maker/blogs/how-to-connect-a-beaglebone-black-to-the-internet-using-usb)_

_Pour un tutoriel sous Linux, voir [ici](https://elementztechblog.wordpress.com/2014/12/22/sharing-internet-using-network-over-usb-in-beaglebone-black/)_

Il est tout d'abord nécessaire de partager la connexion via le cable USB, cela peut se faire relativement facilement sous windows ou linux.

#### Partage depuis windows
Se référer au tutoriel imagé [ici](https://www.digikey.com/en/maker/blogs/how-to-connect-a-beaglebone-black-to-the-internet-using-usb).

#### Partage depuis linux
Tout d'abord, récupérez l'interface sur laquelle la beagle est connectée et l'interface depuis laquelle vous récupérez internet.
```bash
ip a
```
Puis activer le partage de la façon suivante :
```bash
iptables --table nat --append POSTROUTING --out-interface interface_internet -j MASQUERADE
iptables --append FORWARD --in-interface interface_beagle -j ACCEPT
echo 1 > /proc/sys/net/ipv4/ip_forward
```
#### Configuration de la beagle

La beagle peut se connecter à internet avec un peu de configuration supplémentaire (valable jusqu'au reboot) :
```bash
sudo sh -c 'echo "nameserver 8.8.8.8" > /etc/resolv.conf'
sudo route add default gw 192.168.7.1
```

### Mettre à jour la beagle
Pour la suite, il est préférable d'avoir les paquets les plus à jour possible, pour mettre à jour les paquets on peut simplement utiliser apt-get.
```bash
sudo apt-get update
sudo apt-get upgrade
```

Il est aussi important de mettre à jour le **bootloader uboot**, pour ce faire on peut procéder aux commandes suivantes
```bash
# Mise à jour des scripts
cd /opt/scripts/tools/
git pull

# Mise à jour du bootloader
cd developers/
sudo ./update_bootloader.sh
```

### Redimensionner la partition
Par défaut la partition principale ne fait que 3-4Go, pour l'étendre, suivre la procédure décrite [sur cette page](https://elinux.org/Beagleboard:Expanding_File_System_Partition_On_A_microSD).

## Installer ROS

_Cette étape peut être passée pour une image contenant déjà ROS._

### Via les paquets debian (paquets upstream)
Certains paquets sont directement présents dans les repos de debian, ne nécessitant pas l'ajout du repo de ROS. Pour l'installer, il faut simplement utiliser `sudo apt-get install ros-base-dev`.

### Via les paquets officiels
Voir cet article : 

## Configurer le bus CAN
_Cette section s'appuie sur [cet article](https://www.thomas-wedemeyer.de/beaglebone-canbus-python.html)._

Avec les images Debian fournies sur le site officiel, les "devices tree overlays" qui permettent l'utilisation du bus CAN sont installés par défaut.

Ici on utilisera le bus **can1** (pins 24 et 26) et une fréquence de 500kb/s, mais on peut également utiliser le **can0** (pins 19 et 20).

**Attention :** ces commandes seront valides pour un `/boot/uEnv.txt` configuré correctement. La configuration par défaut est suffisante, mais il est possible qu'elle soit modifiée lors des mises à jour (il peut être demandé l'activation des *robotic capes* lors de la mise à jour avec `apt-get update`, qui remplace alors un configuration fonctionnelle par une incomplète), le backup se trouve généralement dans `/boot/uEnv.txt.backup`.

### Mise en place temporaire (à faire à chaque boot)
Pour configurer les pins, on utilisera tout simplement la commande `sudo config-pin p9.xx can` en remplacent **xx** par le numéro de pin.
```bash
sudo config-pin p9.24 can
sudo config-pin p9.26 can
```
La prochaine étape consiste simplement à activer le bus can.
```bash
sudo ip link set can1 up type can bitrate 500000
sudo ifconfig can1 up
```

### Mise en place permanente
Pour éviter de configurer les pins à chaque fois, on peut simplement faire un service qui fait le travail à notre place.

On va donc créer le fichier `/usr/bin/config_pins.sh` à cet effet.
```bash
#!/bin/bash
config-pin p9.24 can
config-pin p9.26 can
```
Puis le rendre exécutable : `sudo chmod a+x /usr/bin/config_pins.sh`.

On écrit ensuite un service dans `/lib/systemd/system/config_pins.service`.
```
[Unit]
Description=Configure pins for CAN1
After=generic-board-startup.service

[Service]
Type=simple
ExecStart=/usr/bin/config_pins.sh

[Install]
WantedBy=multi-user.target
```

Puis on active ce dernier.
```bash
sudo systemctl daemon-reload
sudo systemctl enable config_pins.service
sudo reboot
```

Pour ce qui est de la configuration du **can1**, il faut également ajouter dans `/etc/network/interfaces` la configuration suivante :
```
allow-hotplug can1  
	iface can1 can static  
	bitrate 500000
```

## Télécharger et compiler le code
Sur la beagle, il faut tout d'abord cloner le repo.
```bash
git clone https://github.com/RobotikUTT/Info-2019_BeagleBone_Black.git
cd Info-2019_BeagleBone_Black
```
Il peut être utile d'installer les dépendances requises pour le bon fonctionnement du code, le script d'installation devrait faire le travail : `./scripts/setup_debian.sh`

Une fois ceci fait, on peut compiler avec `catkin_make`.
