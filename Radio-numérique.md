8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s) 


https://github.com/user-attachments/assets/658f5413-8a91-4c5b-872a-124bc629f6ab

# Comment réaliser une radio numérique ?

<img width="682" height="473" alt="image" src="https://github.com/user-attachments/assets/f8430b00-d08f-46ee-a6c0-8f6efbeebdc3" />

## clé USB

avec une clé rtl-sdr v2 un peu ancienne

<img width="452" height="387" alt="image" src="https://github.com/user-attachments/assets/be1fdcdd-36f9-4d7b-baf0-ecc2e08cf203" />

avec une simple clé TNT

<img width="131" height="352" alt="image" src="https://github.com/user-attachments/assets/10711866-55fd-4d19-82c7-9448ebcfc474" />

## avec un navigateur

### avec le navigateur BRAVE

tapez l'adresse 

   https://radio.ea1iti.es/

<img width="718" height="556" alt="image" src="https://github.com/user-attachments/assets/551ab8b1-c5f9-4ee8-87e5-2ccdeb1ab52e" />

cliquez sur le bouton pour installer la clé TNT

### avec le navigateur CHROME 

Cette application ne fonctionne plus ; l'application n'est plus supportée ; le logiciel etait vraiment bien construit

<img width="499" height="217" alt="image" src="https://github.com/user-attachments/assets/4bc47e49-d856-4914-b051-63a8b63fe9b1" />

https://www.rtl-sdr.com/rtl-sdr-radio-receiver-chrome/

## par logiciel

### avec Kodi

    flatpak install flathub tv.kodi.Kodi

pour lancer Kodi

    flatpak run tv.kodi.Kodi

<img width="495" height="294" alt="image" src="https://github.com/user-attachments/assets/54a5306c-ae40-45d9-8f98-3f6dd857a4c7" />

http://esmasol.de/open-source/kodi-add-on-s/fm-radio-receiver/

installer

    sudo apt-get install kodi-pvr-argustv

* Go to [Settings ▶ Add-ons ▶ My Add-ons ▶ PVR Clients](https://kodi.wiki/view/Settings/Services/Weather)
* Open the Information page for the PVR add-on
* Select Enable
* From this page, you can also adjust the add-on settings using the configure button

### montage sous linux

Une galère ! Laurent : il n'y a pas de solution miracle ; beaucoup de bidouille pour installer les pilotes ; prendre le blog rtl-sdr et installer [gqrx](https://github.com/gqrx-sdr/gqrx/releases)"

    https://www.rtl-sdr.com/

<img width="643" height="325" alt="image" src="https://github.com/user-attachments/assets/8f62b832-89d3-4db2-a6e9-33c7aa22b62f" />

montage complique ; mode d'emploi https://wiki.quietlife.nl/manuals/hardware/sdr-gnu-linux ; cela marche en modifiant de pilote RTL2838 DVB-T

    sudo rmmod dvb_usb_rtl28xxu

    sudo modprobe rtl2832_sdr

Puis installer rtl-sdr
    sudo apt-get install rtl-sdr

    rtl_test

Si le port USB est illisible, modifier les règles du fichier /etc/udev/rules.d/20.rtlsdr.rules

    SUBSYSTEM=="usb", ATTRS{idVendor}=="0bda", ATTRS{idProduct}=="2832", GROUP="adm", MODE="0666", SYMLINK+="rtl

relancer l'utilitaire systemctl

    sudo systemctl restart udev

les règles dans udev occasionnent des pannes ; appliquez la commande rm pour les supprimer 

    cd /etc/udev/rules.d
    rm 99-librtlsdr.rules

### réception FM

    rtl_fm -f 95.4e6 -M wbfm -s 200000 -r 48000 - | aplay -r 38400 -f S16_LE

<img width="642" height="257" alt="image" src="https://github.com/user-attachments/assets/0112ca13-a6cf-495c-ab5b-40d47aa382a3" />


https://doc.ubuntu-fr.org/rtl-sdr

### ecouter avec une ligne de commande

nrsc5 est un lecteur FM en ligne de commande 

    nrsc5 95.4 0

https://github.com/theori-io/nrsc5

    sudo apt install git build-essential cmake autoconf libtool libao-dev libfftw3-dev librtlsdr-dev
    git clone https://github.com/theori-io/nrsc5.git
    cd nrsc5
    mkdir build
    cd build
    cmake [options] ..
    make
    sudo make install
    sudo ldconfig

# DAB+

https://aerogus.net/posts/enregistrer-multiplex-radio-dab/

<img width="681" height="139" alt="image" src="https://github.com/user-attachments/assets/57d626c0-bc6f-4856-b638-f0253ea5a593" />

la clé sdr utilisée

<img width="451" height="349" alt="image" src="https://github.com/user-attachments/assets/b5317fed-ce3c-4385-a7bb-6e63c56a4a64" />

# référence

https://medium.com/poka-techblog/a-newbies-guide-to-software-defined-radios-on-kali-linux-part-1-fun-with-fm-radios-3a3589b78608

# [LORA](https://github.com/arnaudrco/exemples/wiki/LORA)