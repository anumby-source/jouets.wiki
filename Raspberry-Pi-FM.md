
arrêt de la FM pour passer au DAB+ ; une webradio montée sur un rapberry pour sauver un recepteur FM !

<img width="678" height="374" alt="image" src="https://github.com/user-attachments/assets/478d13f0-05bf-4b24-aca7-165dfb382c83" />

https://www.framboise314.fr/le-raspberry-pi-comme-emetteur-fm-experimental/

L'antenne est à brancher sur GPIO04

<img width="563" height="576" alt="image" src="https://github.com/user-attachments/assets/428dc2fd-979e-4127-bf33-f3ed219807f4" />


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





<img width="563" height="576" alt="image" src="https://github.com/user-attachments/assets/17282fad-c17f-4cbd-919a-a6bc428310df" />

antenne ici

<img width="600" height="296" alt="image" src="https://github.com/user-attachments/assets/2e9fede5-9ce4-4c99-b56a-d6f520e6e62f" />
