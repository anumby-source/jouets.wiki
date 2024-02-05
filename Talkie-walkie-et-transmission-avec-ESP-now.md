8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog 

Talkie walkie et transmission avec ESP now : j'ai monté 2 esp en émetteur/récepteur de signal pour tester les distances de communication ; la LED clignote lorsque le signal est transmis : "anumby" et "7" un nombre de particules pour notre futur capteur de qualité de l'air QABY

![image](https://github.com/anumby-source/jouets/assets/90700891/ea1d27ba-183b-41d2-ad57-04941a61ccc1)


Pour des transmissions d'information à des distances de l'ordre de 200 m ( à tester ) , le protocole ESP-NOW combine les avantages du Wi-Fi et du Bluetooth. il n’a besoin ni de routeur, ni de passerelle, ni de cloud.

![image](https://github.com/anumby-source/jouets/assets/90700891/441b5e59-b295-489f-b4a5-dcd4629fcb69)

Des exemples de Talkie walkie et de transmission pour des capteurs avec ESP now sont un peu complexes ; j'ai commencé à explorer sur des exemples simples en utilisant la bibliothèque espnow 

![image](https://github.com/anumby-source/jouets/assets/90700891/3dca1a77-c412-4d40-816b-918d9aac8734)


Lors de la première utilisation, le récepteur me donne son adresse (MAC) 

https://github.com/anumby-source/jouets/blob/main/espnow-recepteur/espnow-recepteur.ino

![image](https://github.com/anumby-source/jouets/assets/90700891/3052ea5d-8929-43bf-8271-a3304ea51d74)

Je recopie l'adresse dans le code émetteur

https://github.com/anumby-source/jouets/blob/main/espnow-emetteur/espnow-emetteur.ino

Les 2 esp communiquent 

![image](https://github.com/anumby-source/jouets/assets/90700891/d4b0ac3c-d14c-41e2-91b9-010e7b772c58)

Dans le code, je dois noter à la main l'adresse ; il est possible de faire un "auto pairing" ; l’émetteur envoie son adresse dans le message reçu par les autres esp pour s'enregistrer automatiquement

# références

## utilisation  bibliothèque espnow

https://www.aranacorp.com/fr/communication-entre-deux-esp8266-avec-esp-now/


## échanges de données

https://tingene.com/blog/index.php?page41

![image](https://github.com/anumby-source/jouets/assets/90700891/2d6e252e-0e55-46a5-875e-018154e79d67)

Chaque esp fournit une information de capteur 

![image](https://github.com/anumby-source/jouets/assets/90700891/fbed5b1c-542b-4671-bb11-061af0ce2488)

https://turboflip.de/esp-now-multiplayer/

## Protocole nrf24l01

Le circuit est maintenant ancien ; moins facile pour créer des réseaux ; nrf24l01 est très pratique pour faire de la communication point à point à distance supérieure au simple wifi

![image](https://github.com/anumby-source/jouets/assets/90700891/2fc657d4-aab1-41a4-8a32-9422038755df)

## Utilisation ESP Now

https://github.com/atomic14/esp32-walkie-talkie

https://hackaday.com/2023/12/08/diy-walkie-talkie-with-esp32-and-esp-now/

![image](https://github.com/anumby-source/jouets/assets/90700891/08e82cc3-7941-40a7-87b6-0f0cb2464556)

Le "PPT" push to talk dans Elektor https://www.elektormagazine.com/articles/diy-walkie-talkie-based-on-esp-now

![image](https://github.com/anumby-source/jouets/assets/90700891/13f2f20e-08dc-44f1-bd83-bfb9d3b35741)

Pages connexes

1. [robot-a-deux-roues-motorisé](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie###)
1. [récréations mathématiques](https://github.com/anumby-source/jouets/wiki/Math)
1. [télécommande-IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
1. [jouets](https://github.com/anumby-source/jouets/wiki)
1. [Jouets à réparer](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-r%C3%A9parer)
1. [Animations-2024](https://github.com/arnaudrco/visio/wiki/Animations-2024)
1. [Animations-2023](https://github.com/arnaudrco/visio/wiki/Animations-2023)
1. [Animations-2022](https://github.com/arnaudrco/visio/wiki/Animations-2022)
1. [Animations-2021](https://github.com/arnaudrco/visio/wiki/Animations-2021)
1. [Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
1. [Status de l'association](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
1. [Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
1. [Tiers Lieu 2020](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
1. [Zéro déchet 2021](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)
1. [Visio OTOMAT 2021-2022](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Low-Tech 2023](https://github.com/arnaudrco/visio/wiki/Low-Tech)
1. [Transmission-des-savoirs](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
1. [Repair Café à Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
1. [Olympiade et appels à projets](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
*   [Video](https://github.com/arnaudrco/visio/wiki/Video)
*  [Mode-d'emploi-pour-ajouter-des-animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
*  [Mode-d'emploi-pour-ajouter-des-articles](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-articles)

Pour aller plus loin sur les ateliers https://github.com/arnaudrco/exemples/wiki/Proto-204