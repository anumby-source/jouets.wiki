8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Ne jetez pas votre récepteur à cause de l'arrêt de la FM pour passer au DAB+ ; une webradio montée sur un rapberry pour sauver un récepteur FM !

<img width="678" height="374" alt="image" src="https://github.com/user-attachments/assets/478d13f0-05bf-4b24-aca7-165dfb382c83" />

https://www.framboise314.fr/le-raspberry-pi-comme-emetteur-fm-experimental/


    cd /home/pi
    sudo apt-get install ffmpeg sox oggfwd
    sudo apt-get install lame libsox-fmt-mp3
    sudo apt-get install libsndfile1-dev
    sudo apt-get install git
    git clone https://github.com/ChristopheJacquet/PiFmRds.git
    cd PiFmRds/src
    make clean
    make

lancer l'émission avec 

    sudo ./pi_fm_rds

L'antenne est à brancher sur GPIO04

<img width="563" height="576" alt="image" src="https://github.com/user-attachments/assets/17282fad-c17f-4cbd-919a-a6bc428310df" />

antenne ici

<img width="600" height="296" alt="image" src="https://github.com/user-attachments/assets/2e9fede5-9ce4-4c99-b56a-d6f520e6e62f" />
