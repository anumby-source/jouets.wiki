8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

comment obtenir l'affichage des transports en commun à distance ? j'ai encore raté mon RER : navigo, transilien, scnf connect, les noms changent et les sites ne sont pas à jour ; le projet est de reprendre directement les données brutes et de les afficher sur un petit écran avec un [Afficheur papier électronique](https://github.com/arnaudrco/exemples/wiki/Afficheur-papier-%C3%A9lectronique)

![image](https://github.com/anumby-source/jouets/assets/90700891/6109d9ec-e3ec-44a6-ab62-8599114527a7)

# les données NAVIGO

NAVIGO change souvent ; iledefrance-mobilites pour créer un point d'entrée [ile-de-france-mobilites](https://prim.iledefrance-mobilites.fr/fr/donnees-dynamiques/idfm-ivtr-requete_unitaire?type=k)

La documentation 

![image](https://github.com/anumby-source/jouets/assets/90700891/ffb4f011-0bea-46c9-9149-1e75ac02388b)


# affichage des données en gare

En rentrant 

     monrer.fr

![image](https://github.com/anumby-source/jouets/assets/90700891/535970e0-3dca-407e-ba7a-0bc8d81bd977)

# projets anciens

avant c'était possible ; https://x0r.fr/blog/32

http://blog.lequellec.xyz/prochain-train-esp8266-ssd1306-api-ratp

![image](https://github.com/anumby-source/jouets/assets/90700891/ac92b81e-e787-447c-8818-8178da17f7d8)

code en cours [ici](https://github.com/anumby-source/jouets/tree/main/board-metro)

# données open data

    https://nanoratp.org/

la publication des données en open data est obligatoire 

![image](https://github.com/anumby-source/jouets/assets/90700891/19ca7b25-fff4-46e3-8fc7-e8e66f059cfc)

# API

Un API qui marchait pour avoir les informations ( indépendante de RATP )

    https://api-ratp.pierre-grimaud.fr/v4/

![image](https://github.com/anumby-source/jouets/assets/90700891/432c712d-0d00-4cd1-a525-eee57d23c1eb)

Exemple de requête pour récupérer les horaires des prochains métros de la ligne 8 en direction de Balard à la station Daumesnil :

    GET https://api-ratp.pierre-grimaud.fr/v4/schedules/metros/8/daumesnil/R

![image](https://github.com/anumby-source/jouets/assets/90700891/0f141235-26b4-4ab5-a7af-af018843794a)

Pierre Grimaud est bloqué ; pour nanoratp.org : idem ; pour l'instant, les données sont encore en mode expérimental ou inaccessibles ; merci de passer le message à ratp pour qu'ils ouvrent leurs données 

https://data.ratp.fr/api/v1/console/datasets/1.0/search/

1. [Afficheur papier électronique](https://github.com/arnaudrco/exemples/wiki/Afficheur-papier-%C3%A9lectronique)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous)
1. [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)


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
