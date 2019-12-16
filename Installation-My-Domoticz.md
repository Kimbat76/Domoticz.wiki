Je vais décrire ici le process suivi pour l'installation de Domoticz sur mon raspberry B+ avec un disque dur externe.

# A. Table of contents
* [B. Installation du système Raspbian](#b-installation-du-syst%C3%A8me-raspbian)
    * [B.1. Copie système Raspbian](#b1-copie-syst%C3%A8me-Raspbian)
    * [B.2. Configuration pour utilisation disque dur externe USB](#b2-configuration-pour-utilisation-disque-dur-externe-usb)
    * [B.3. 1er démarrage du raspberry](#b3-1er-d%C3%A9marrage-du-raspberry)
* [C. Installation Domoticz](#c-installation-domoticz)
    * [C.1. Installation Domoticz]()
    * [C.2. Configuration de Domoticz]()
* [Z. liens externes](#z-liens-externes)

# B. Installation du système Raspbian
## B.1. Copie système Raspbian
1. Aller sur la page des downloads des images Raspbian : [raspbian images download](https://www.raspberrypi.org/downloads/raspbian/)
1. Télécharger l'image lite
1. Une fois récupérer sur son ordinateur, décompresser le zip
1. dans un premier temps, copier les 100 premiers Mo sur la carte µSD  
`sudo dd if=/home/user/download/2019-09-26-raspbian-buster-lite.img of=/dev/sds bs=1M count=100 && sudo sync`  
1. dans un second temps, copier l'image sur un disque dur USB  
`sudo dd if=/home/user/download/2019-09-26-raspbian-buster-lite.img | pv -tpreb | sudo dd of=/dev/sdh bs=4M && sudo sync`

NB :
* chemin du fichier img à adapter selon le lieu où vous avez télécharger l'image à l'étape précédente  
* device de la carte sd _/dev/sds_ ou du disque USB _/dev/sdh_ à adapter en fonction de votre ordinateur (commande pour aider à identifier votre périphérique `lsblk -d -o NAME,SIZE,MODEL`)
## B.2. Configuration pour utilisation disque dur externe USB
1. Sous Gparted, suppression de la partition root_fs de la carte µSD (partition _/dev/sds2_).  
Ignorer les avertissements d'une partition qui déborde de la taille du support si comme moi vous avez pris une carte de 1 Go
1. Sous Gparted, extension de la partition root_fs du disque dur USB (partition _/dev/sdh2_).  
Dans mon cas, je possède un disque de 60 Go (enfin 60 milliard d'octets, soit à peine 56 Go), afin de pouvoir dupliquer pour faire des tests et avoir une partition de backup, j'ai agrandi la partition root_fs à 15 Go. L'idée est de dupliqué la partition _/dev/sdh2_ en _/dev/sdh3_ pour du test et _/dev/sdh4_ pour du backup. Je détaillerai cela dans un prochain paragraphe/page.
1. modification de l'étiquette de boot de la µSD en pi_boot. (lors du montage automatique sous Ubuntu, cela permet de les retrouver plus vite)
1. modification de l'étiquette de root du disque externe USB en pi_root (pi_root_test pour la copie qui sert de test et pi_root_bkp pour la sauvegarde)
1. On monte la partition pi_boot pour modifier le fichier cmdline.txt.  
On remplace `root=PARTUUID=6c586e13-02` par `root=/dev/sda2`, où _/dev/sda2_ sera la partition pi_root du disque dur USB  
1. On monte la partition pi_root pour modifier le fichier `/etc/fstab` pour que le root_fs pointe vers _/dev/sda2_
1. démonter toutes les partitions et insérer µSD dans le pi et brancher disque USB sur le pi.

Tips :
* _améliorer pour utiliser les PARTUUID, avec un script qui pourra changer le lien vers cmdline.txt en fonction de la partition prod ou test qu'on souhaite utiliser_
* indiquer les étapes pour renommer les labels des partitions.
## B.3. 1er démarrage du raspberry
1. Au 1er démarrage, il indiquera un message d'avertissement d'impossibilité d'étendre la partition. Accepter.
1. Au 2nd démarrage, logguer vous avec le compte _pi_ et le password par défaut _raspberry_ [raspbian user](https://www.raspberrypi.org/documentation/linux/usage/users.md) ou [Initial Raspberry Pi Setup
](https://www.domoticz.com/wiki/Initial_Raspberry_Pi_Setup)
1. Pour changer le password, 2 options :  
    1. suivre les recommandations dans le lien précédent
    1. utiliser le _raspi-config_  
`raspi-config`, puis sélectionner _1 Change User Password_, un nouveau mot de passe va vous êtes demandé, 2 fois pour vérifier la frappe clavier. Ensuite retour à l'écran de _raspi-config_. Si vous souhaitez uniquement changer le mot de passe, vous pouvez sortir, sinon, rester dans le menu et passez à l'étape suivante.
1. Modification des paramètres du pi. On va utiliser le _raspi-config_. Si vous n'êtes pas encore dans le menu, lancez `sudo raspi-config`
    1. Network Options -> Hostname, et changez le hostname
    1. Localisation Options -> Change Timezone -> Europe -> Paris
    1. Localisation Options -> Change Keyboard Layout (si besoin, pour ma part ayant un clavier UK, je ne touche pas)
    1. Interfacing Options -> SSH -> Yes, pour activer le server SSH
    1. Interfacing Options -> 1-Wire -> Yes, pour activer (pas encore eu le besoin car Domoticz pas installé, mais de mémoire il va me le falloir)
    1. Advanced Options -> Memory Split -> 32 (pour la mémoire, n'utilisant pas la partir interface GPU, 32 suffisent)
    1. Overlay FS -> NO -> Ok -> Yes (pour éviter de casser, en cas de maj, penser à la remonter en RW) prise en compte au prochain redémarrage -> Ok
    1. Update (pour mettre à jour de raspi-config)
    1. Une fois fini, quittez en choisissant _Finish_
1. Update the raspbian OS to the latest version
    1. ` sudo apt-get update`
    1. ` sudo apt-get upgrade` (pensez à remonter votre FS /boot en rw pour éviter les erreurs d'accès).

très largement inspiré d'un article du [blog uggy-Système-de-fichier-Raspberry-sur-clé-USB](https://blog.uggy.org/?post/2013/04/23/Syst%C3%A8me-de-fichier-Raspberry-sur-cl%C3%A9-USB)  

[retour Table of contents](#a-Table-of-contents)

# C. Installation et configuration de Domoticz
## C.1. Installation de Domoticz
L'installation de Domoticz est faite selon la page [Install Domoticz du Wiki](https://www.domoticz.com/wiki/Raspberry_Pi#Install_Domoticz)  
`curl -L https://install.domoticz.com | bash`

## C.2. Configuration de Domoticz lors de l'installation
A la fin de l'installation, on rentre dans un menu de configuration.
1. Valider par _ok_ sur l'avertissement qu'il faut une adresse IP fixe. Dans mon cas, cela est servi par le serveur DHCP qui réserve toujours la même adresse IP à mon Domoticz
1. Choix des services HTTP. Ne conserver que le service HTTPS
1. Port du HTTPS, conserver 443
1. Répertoire d'installation, conserver /home/pi/domoticz
NB : log dans /etc/domoticz

## C.3.Configuration de Domoticz depuis l'interface à la 1ère connexion
1. Menu setup (tournevis & clé) -> Settings
    1. System -> User Interface : Language à _French_
1. Apply Settings
1. Menu setup -> Hardware

[retour Table of contents](#a-Table-of-contents)

# Y. Vrac
`fsck.fat -a -w -v '/dev/sde1'`  
`mlabel ::'pi_boot_bkp' -i '/dev/sdg1'`  
`e2fsck -f -y -v -C 0 '/dev/sde2'`  
`e2image -ra -p '/dev/sdg2' '/dev/sdg4'`  
`e2label '/dev/sdg4' 'pi_root_bkp'`

# Z. liens externes
[Installation](Installation-Domoticz)

[retour Table of contents](#a-Table-of-contents)