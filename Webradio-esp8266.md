8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Des hauts parleurs ou des anciennes enceintes de PC recyclées en une radio internet 

# [webradio](https://github.com/arnaudrco/exemples/wiki/Webradio)

montage facile avec un esp32S3 et plus compliqué en ajoutant de la mémoire ( SDRAM ) sur un esp32 doté d'écran tactile

# un montage avec un esp8266

montage ancien facile avec un esp8266 ou un esp32 sans mémoire spéciale ( SDRAM )

<img width="383" height="483" alt="image" src="https://github.com/user-attachments/assets/f4da8055-e58a-4825-90ea-16a20f01c2a0" />

[CODE](https://github.com/arnaudrco/exemples/tree/main/WebRadio)

<img width="571" height="363" alt="image" src="https://github.com/user-attachments/assets/1536edec-b348-4c7a-8b13-03c66af43bfe" />


Source https://kevinsaye.wordpress.com/2021/03/03/using-an-esp8266-pcm5102a-for-an-mp3-internet-radio/

# un montage avec un esp32

Le mode d'emploi est en anglais mais cette petite radio sans écran est facile à installer ; avec un esp32 à la place de esp8266 les performances sont correctes.

* In Arduino add the ESP8266 Board Manger, discussed here: https://github.com/esp8266/Arduino/blob/master/README.md#using-git-version
* In Arduino, add the library ESP8266Audio
* In Arduino, select the sample code File –> Examples –> ESP8266Audio –> WebRadio
* In Arduino, set the CPU Frequency to 160 MHz Tools –> CPU Frequency
* Set your STASSID and STAPSK in the code
* Upload the code to your ESP then open the serial monitor
* Open your browser to the URL provided in the serial monitor
* In the web browser, type the URL for an MP3 file, such as http://kvbstreams.dyndns.org:8000/wkvi-am as shown below

le son est haché avec ce montage ancien esp8266 très simple ; esp8266 est très pratique pour tester le convertisseur I2S

* RX  Din
* D4  Lrc
* D8  Bck

Sck est relié à la masse

une page internet

<img width="708" height="382" alt="image" src="https://github.com/user-attachments/assets/e85d70b9-2ebc-400c-8e0e-0c96ca3fd661" />

en changeant l'adresse

<img width="573" height="271" alt="image" src="https://github.com/user-attachments/assets/ad1f07b6-2d06-41a3-87f7-b19e71445d6c" />

le son est bien meilleur avec un esp32, les broches 22, 25 et 26 

* GPIO 22 Din
* GPIO 25 Lrc 
* GPIO 26 Bck

<img width="455" height="392" alt="image" src="https://github.com/user-attachments/assets/48f19002-14a6-4e67-a444-cb1a4d0cd050" />


## construction 

<img width="803" height="503" alt="image" src="https://github.com/user-attachments/assets/563072d1-b113-4df3-915e-7a012ba56169" />

Télécharger avant audioI2S le [zip](https://github.com/schreibfaul1/ESP32-audioI2S) avant ; code [testé](https://github.com/arnaudrco/CROUS-micro-python/blob/main/jack.h)

<img width="594" height="360" alt="image" src="https://github.com/user-attachments/assets/dfe13865-6c5a-4aff-8496-ab67b1e28831" />


## logiciel

<img width="670" height="517" alt="image" src="https://github.com/user-attachments/assets/73171380-597b-42af-b751-1974e4cf4b02" />

MAX98357A (sortie haut parleur 3W) ou PCM5102a (sortie jack)

<img width="354" height="216" alt="image" src="https://github.com/user-attachments/assets/396b09ae-e90e-4480-ba76-0d340b9fba5f" />

