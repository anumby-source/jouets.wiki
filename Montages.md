8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

# garder la mémoire de projets simples

J'ai toujours cru qu'internet avait une mémoire éternelle des montages ; que les composants que je commandais étaient fiables ; que les tutos trouvés seraient la panacée. Ben non : au bout d'un temps très court, les bibliothèques étaient devenues obsoletes ou introuvables, mes composants ne répondaient pas , et j'ai trouvé trop de tutos compliqués inutilement ou des vidéos longues, avec des publicités, sans résultat tangible au bout. 

![image](https://github.com/anumby-source/jouets/assets/90700891/9915b482-56c8-4985-9e0b-093757cf9bf5)

Garder la mémoire de projets simples pour les partager en association comme des bonnes graines que l'on échange !

![image](https://github.com/anumby-source/jouets/assets/90700891/52f3bd5d-cbf1-445c-9838-55a7a35561ca)

# Montages sans soudure

J'utilise des plaques de 170 trous (" breadboard" ) en utilisant les 2 cotés et la partie centrale pour installer sans soudure en quelques clics les composants. Aucun fil n'est visible : ils sont cachés sous le module [arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino),  [esp](https://github.com/arnaudrco/CROUS-micro-python/wiki) ou [raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki)

![image](https://github.com/anumby-source/jouets/assets/90700891/25094ae7-bef7-4954-8e66-434f3fa30a77)


## plein de capteurs économiques

le monde arduino est riche !

![image](https://github.com/anumby-source/jouets/assets/90700891/a7191070-ffcc-43f1-99e7-5f3c37041b5b)

## Détecteurs de gaz

![image](https://github.com/anumby-source/jouets/assets/90700891/bfba07fc-5785-44ec-8e48-e9d4fe190115)

## matrices de LED

![image](https://github.com/anumby-source/jouets/assets/90700891/9829cbfe-5ea6-4fef-8db8-6b4995855ad1)

## montage sans soudure

### un dé électronique sans soudure

![image](https://github.com/anumby-source/jouets/assets/90700891/3fcf93f8-52cc-451a-bb8e-ad857bd828ec)

les fils d'alimentation de l'afficheur sont discrètement placés sous le module arduino

![image](https://github.com/anumby-source/jouets/assets/90700891/c805225c-1276-45a1-99bd-355e2b4094a8)

Les [Montages](https://github.com/anumby-source/jouets/wiki/Montages) ou les [jouets](https://github.com/anumby-source/jouets/wiki) sont réalisés en quelques clics en ajoutant un [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous) un  [afficheur](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110) des [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs) des [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs) sans aucune [soudure]( https://github.com/anumby-source/jouets/wiki/Test)

[clique et test](https://github.com/anumby-source/jouets/blob/main/clique-et-test/read-me-clique-et-teste.pdf) ;
[une boîte à musique](https://github.com/arnaudrco/exemples/blob/main/read-me-boite-a-musique.pdf) ;
[orienter une cellule solaire pour suivre la lumière](https://github.com/arnaudrco/exemples/blob/main/read-me-tracker.pdf) ;
[un jeu Jacadi](https://github.com/arnaudrco/exemples/blob/main/read-me-jacadi.pdf) ;
[un caméléon](https://github.com/arnaudrco/exemples/blob/main/cameleon/read-me-cameleon.pdf)


nous avons souvent des pannes de capteurs ou de logiciel : un aspirateur qui s'arrête pour un capteur de dépression déréglé, une sécurité comme un système anti-pincement bloquant la remontée d'une fenêtre de voiture, ou une sécurité enfant un toit ouvrant.. 

l’objectif est dans un premier d'avoir une série amusante de montages faciles à faire et à partager ; nous utilisons les montages pour comprendre les composants ; à titre personnel, au lieu d'avoir des composants stockés dans mon garage j'ai des démonstrateurs pour faire fonctionner chaque composant et le tester. C'est très pratique pour vérifier la qualité !

nous disposons d'une multitude de composant de l'univers arduino (5V) ou de l'écosystème développé autour des smartphones (3.3V), souvent compatibles les uns et les autres grâce à des micro-contrôleurs que nous appellerons plus simplement des automates. Dans le monde arduino, l'automate après une phase d'initialisation ( setup ) exécute une boucle à l'infini (loop) 

nous n'avons pas cherché le montage d'un projet complet et complexe, nous prenons un composant élémentaire pour comprendre son fonctionnement , avec le moins de développement et de soudure possible ! un automate va prendre les données d'un capteur pour afficher ses sorties, ou donner des ordres pour actionneur : moteur, servo, lampe, ... 


Fichiers Pdf [premiers montages d'électronique](https://github.com/arnaudrco/exemples/blob/main/read-me-electronique.pdf) ,
[une voiture tournesol simple](https://github.com/arnaudrco/exemples/blob/main/read-me-tournesol.pdf) , 
[réaliser une horloge à marée](https://github.com/arnaudrco/festisol/blob/main/read-me-horloge.pdf) ,
[réparer des batteries pour faire du zéro déchet](https://github.com/arnaudrco/exemples/blob/main/Zero-dechet.pdf)

voir les [matrices-de-diodes](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#matrices-de-diodes) dans le blog https://www.repaircafe-orsay.org/un-nouvel-atelier-confine-pour-le-repair-cafe/

![image](https://github.com/anumby-source/jouets/assets/90700891/0938eb7e-2c88-4c38-8c64-c17a1a044b1e)

J'utilise des plaques de 170 trous (" breadboard" ) en utilisant les 2 cotés pour installer sans soudure en quelques clics les composants autour. Aucun fil n'est visible : ils sont cachés sous le module [arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino),  [esp](https://github.com/arnaudrco/CROUS-micro-python/wiki) ou [raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki). Les [Montages](https://github.com/anumby-source/jouets/wiki/Montages) ou les [jouets](https://github.com/anumby-source/jouets/wiki) sont réalisés en quelques clics en ajoutant un [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous) un  [afficheur](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110) des [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs) des [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs) et [sans soudure]( https://github.com/anumby-source/jouets/wiki/Test)

![image](https://github.com/anumby-source/jouets/assets/90700891/0c61aff2-5bf4-4732-a64b-eacc6d3fe551)

Pages connexes

1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous)
1. [Arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)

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


[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)