8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

J'ai longtemps hésité à faire une page Pi : il y a tellement de tutos qui existent sur internet ; les Pi sont chers par rapport aux Pico mais il existe des anciens Pi souvent donnés ou jetés ; un jour, le jeune Clément m'a demandé : que peut on faire avec un Pi ?

# les derniers Pi

La promesse du Raspberry Pi est de réaliser un petit PC sous Linux à moindre coût

![image](https://github.com/anumby-source/jouets/assets/90700891/9a84f50c-2793-4e63-9e1c-7e7edd13965e)


les derniers Pi ne sont pas donnés ! La version la plus puissante est avec un format carte de crédit (cm4)

![image](https://github.com/anumby-source/jouets/assets/90700891/076aa55d-5b0c-4649-bf98-a55c0ab889e8)

il existe des cartes dites "équivalentes" comme les BT1 

![image](https://github.com/anumby-source/jouets/assets/90700891/d0f5382c-2ccb-4acd-9870-9578fdae99a0)

Les orange Pi, Banana Pi, etc ne sont pas complètement compatibles mais peuvent faire une serveur [domotique](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation#serveur-domoticz)

![image](https://github.com/anumby-source/jouets/assets/90700891/9120c01b-d2bc-4037-ac30-fddd36c1f46c)

La pénurie de composants coûte cher ; j'ai une préférence pour le raspberry Pico plus petit, frugal en énergie et économe !

# raspberry Pi ou [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) ?

Le débat a passionné l'anumby : fallait il commencer par un Pi ou un Pico ? D'abord, il faut comprendre ce que c'est un [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki). Le pico est très orienté micro controlleur pour une multitude de composants avec des kits très riches

![image](https://github.com/anumby-source/jouets/assets/90700891/45838278-ab15-4ffc-a097-e573c0399327)

# Pi comme une boite à musique

je n'avais pas de son sur le Pi ; avant de commencer faire un clic droit sur l'icone son pour régler la sortie HDMI sur TV ou Jack pour des écouteurs 

![image](https://github.com/anumby-source/jouets/assets/90700891/de89041b-3151-453b-bdb6-db5d3460846e)

J'ai donné à Clément un ancien raspberry, un cable HDMI et une carte SD comme pour les appareils photos avec un enregistrement de l'image  [comment-installer-openelec-sur-raspberry-pi-2](https://www.raspberrypi-france.fr/comment-installer-openelec-sur-raspberry-pi-2/)

![image](https://github.com/anumby-source/jouets/assets/90700891/ccfaf1c4-3cd2-47bf-b29e-dcca25519add)

Et si un ami ne me donne pas de carte SD ? Il faut être patient sans carte toute préparée. Le fichier est assez Sous Linux, un clic pour extraire le fichier 

![image](https://github.com/anumby-source/jouets/assets/90700891/12dd6e9e-7be3-4ea6-922c-f42f980d8e24)

# Pi comme piano

un Pi va servir pour écouter un clavier de piano USB

![image](https://github.com/anumby-source/jouets/assets/90700891/92d23032-3fd1-4633-a3e3-6eea233a2a88)

Le clavier de piano est connecté sur le Pi sans alimentation autre que la prise USB

![image](https://github.com/anumby-source/jouets/assets/90700891/5bcce8d6-f263-4dbc-a5a6-4f67c2ce070f)

Les petits claviers USB n'ont pas toujours de sortie pour des écouteurs. C'est bien d'avoir un clavier de piano : j'ai joué avec [SamplerBox](https://github.com/josephernest/SamplerBox)

![image](https://github.com/anumby-source/jouets/assets/90700891/ac638655-16f9-452f-afe4-240fe73118bc)

Il existe une image disque [samplerbox](https://www.samplerbox.org/) ; j'ai suivi l'installation en Python

     sudo apt update
     sudo apt -y install git python3-pip python3-smbus python3-numpy libportaudio2 
     sudo apt -y install raspberrypi-kernel  # quite long to install, do it only if necessary, it solves a "no sound before 25 second on boot" problem
     sudo pip3 install cython rtmidi-python cffi sounddevice pyserial

Il faut être patient ; je copie le github

     git clone https://github.com/josephernest/SamplerBox.git
     cd SamplerBox
     sudo python3 setup.py build_ext --inplace

Et je lance le programme en Python

     sudo python3 samplerbox.py

Une fenêtre apparaît: le clavier est pris en compte 

![image](https://github.com/anumby-source/jouets/assets/90700891/189f50ca-1dc6-4590-b5f6-b47a6e0b8578)

Je branche mon casque en vérifiant que la sortie est bien sur prise Jack (icône son) : ça marche !

# Pi avec un disque externe amovible SSD

la mise au point avec des cartes mémoires SD  me paraissait fastidieuse 

![image](https://github.com/anumby-source/jouets/assets/90700891/c5d09c3b-4ed5-4e76-85e5-335b1795121e)

Pas facile pour les anciens Pi pour [booter-un-raspberry-sur-une-cle-usb-ou-un-disque-dur](https://domotique-home.fr/booter-un-raspberry-sur-une-cle-usb-ou-un-disque-dur/)

C'est automatique pour le dernier Pi

* [piano-pour-adulte-debutant](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki)
* [références](https://github.com/arnaudrco/visio/wiki/R%C3%A9f%C3%A9rences)
* [Animation jardin solaire 2023](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
* [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
* [Atelier Bois](https://github.com/arnaudrco/exemples/wiki/Atelier-Bois)
* [Atelier numérique](https://github.com/arnaudrco/exemples/wiki/Atelier-num%C3%A9rique)
* [Atelier soudure brasure](https://github.com/arnaudrco/exemples/wiki/Atelier-soudure---brasure)
* [Atelier textile](https://github.com/arnaudrco/exemples/wiki/Atelier-Textile)
* [Batterie](https://github.com/arnaudrco/exemples/wiki/Atelier-Batterie)
* [Poulailler](https://github.com/arnaudrco/exemples/wiki/Poulailler)
* [Eolienne](    https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Plusieurs-panneaux-solaires](    https://github.com/arnaudrco/exemples/wiki/Plusieurs-panneaux-solaires)

Liste des ateliers [ici](https://github.com/arnaudrco/exemples/wiki/Proto-204)