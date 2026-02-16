8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s) 

![image](https://github.com/arnaudrco/visio/assets/90700891/6c3d7d96-5ff9-4ac5-911c-82b24738ee91)

Avec les deux mains Theremine pour jouer de la musique et piano de l'autre main ; l'enceinte est récupérée sur un vieux PC et le capteur (modèle ultrason) est tout au fond : cela amuse beaucoup les enfants !

<img width="737" height="576" alt="image" src="https://github.com/user-attachments/assets/3385d83a-3be6-4998-9b96-bc7fce20e611" />



Réalisations de deux versions simplifiées du Theremin ; une résistance commandée par la lumière fait varier l'intensité ; modèle à ultrason à gauche et capteur laser temps de vol à droite.

<img width="596" height="531" alt="image" src="https://github.com/user-attachments/assets/f4dd00dd-b5ed-44b3-8790-cb802c1885fa" />

Comment jouer de la musique avec les mains ? Il existe des versions commerciales de Theremin ; c'est amusant de construire son propre exemplaire avec des capteurs de lumière ou de distance 

<img width="324" height="155" alt="image" src="https://github.com/user-attachments/assets/cfec8ccd-c6a2-4bc5-b563-fcac546683f2" />

<img width="423" height="313" alt="image" src="https://github.com/user-attachments/assets/eea75048-8c34-4597-ae70-4c23cb2d90ed" />


# Theremine

<img width="619" height="582" alt="image" src="https://github.com/user-attachments/assets/f5753287-a628-48aa-9420-52193f278791" />

"Composé d'un boîtier électronique équipé de deux antennes, l'instrument a la particularité de produire de la musique sans être touché par l’instrumentiste. Dans sa version la plus répandue, la main droite commande la hauteur de la note, en faisant varier sa distance à l’antenne verticale. L’antenne horizontale, en forme de boucle, est utilisée pour faire varier le volume selon sa distance à la main gauche."

source : wikipedia

# orgue à lumière

Montage d'un buzzer piezzo emettant un son dont la fréquence correspond à la luminosité percue par une photorésistance

<img width="296" height="347" alt="image" src="https://github.com/user-attachments/assets/ebc0c44a-a409-46ab-985c-e6420b757fd6" />

le montage utilise une photo resistance 

<img width="551" height="589" alt="image" src="https://github.com/user-attachments/assets/331971c1-902d-4f6c-af41-d00e59723540" />


ref : https://innovation.iha.unistra.fr/books/1-fablab-vos-projets/page/theremine-arduino

# par ultrason

<img width="536" height="286" alt="image" src="https://github.com/user-attachments/assets/4b96729c-4a01-4f33-9296-9186e60eee6c" />

avec un ampli PAM

<img width="1077" height="722" alt="image" src="https://github.com/user-attachments/assets/4df17b0a-eab4-48a3-b892-77b473e6523e" />


## fonctionnement

Le son varie en fonction de la distance ; avec un capteur à ultrasons, lorsque le musicien enlève ses mains, les capteurs mesurent la distance jusqu’au plafond ; lorsque la distance dépasse une valeur prédéfinie, le son est coupé.

<img width="541" height="263" alt="image" src="https://github.com/user-attachments/assets/5ccbba21-a3b7-4d89-9b9f-e82165f998a6" />

montage sur arduino , le schéma ne correspond pas et l'ampli n'est pas celui du code proposé par le site arduino ; mais l'idée est bonne 

<img width="570" height="540" alt="image" src="https://github.com/user-attachments/assets/9dc60b8e-0688-483c-9e3b-feea4c4a07f0" />

Si vous n'avez pas l'amplificateur LM358 : version Buzzer branché sur D9

<img width="670" height="445" alt="image" src="https://github.com/user-attachments/assets/9a63f490-0826-4b3a-9b93-dd357e2a77d6" />


https://projecthub.arduino.cc/tdelatorre/theremino-a-theremin-made-with-arduino-3e661f

# avec un LIDAR

version en Python ; un télémètre laser calcule la distance 

<img width="539" height="588" alt="image" src="https://github.com/user-attachments/assets/94c8c6c1-650d-4aac-8a87-a2a1041e4d56" />

buzzer sur broche 3 avec un ampli PAM8403 ; il est très petit avec un esp32C3 

<img width="331" height="412" alt="image" src="https://github.com/user-attachments/assets/b92e0a60-449e-47cc-8d33-3a3af83e8cf0" />

[CODE](https://github.com/anumby-source/jouets/blob/main/theremin-son/vl53)



https://www.grzesina.de/az/theremin/magicmusic.pdf
