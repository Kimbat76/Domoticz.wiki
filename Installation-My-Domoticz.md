Je vais décrire ici le process suivi pour l'installation de Domoticz sur mon raspberry B+ avec un disque dur externe.

# A. Table of contents
* [B. Installation du système Raspbian](#b-installation-du-syst%C3%A8me-raspbian)
* [Z. liens externes](#z-liens-externes)

# B. Installation du système Raspbian
1. Aller sur la page des downloads des images Raspbian : [raspbian images download](https://www.raspberrypi.org/downloads/raspbian/)
1. Télécharger l'image lite
1. Une fois récupérer sur son ordinateur, décompresser le zip
1. dans un premier temps, copier les 100 premiers Mo sur la carte microSD  
`sudo dd if=/home/user/download/2019-09-26-raspbian-buster-lite.img of=/dev/sdi bs=1M count=100 && sudo sync`  
**NB :** chemin du fichier img à adapter selon le lieu où vous avez télécharger l'image à l'étape précédente  
device de la carte sd _dev/sdi_ à adapter en fonction de votre ordinateur (commande pour aider à identifier votre périphérique `lsblk -d -o NAME,SIZE,MODEL`)

très largement inspiré d'un article du [blog uggy-Système-de-fichier-Raspberry-sur-clé-USB](https://blog.uggy.org/?post/2013/04/23/Syst%C3%A8me-de-fichier-Raspberry-sur-cl%C3%A9-USB)  
retour [Table of contents](#a-Table-of-contents)

# Z. liens externes
[Installation](Installation-Domoticz)