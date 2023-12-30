8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) organigramme et communication  [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki)micro-python [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog ateliers numériques 

Pas facile de jouer sans bras pour un robot ; des kits existent : j'ai pris une version sans électronique avec un code fait maison

![image](https://github.com/arnaudrco/exemples/assets/90700891/8c54a6a2-9f2b-480c-9134-44602e8f0a64)

Pour commander les 4 servos; le joystick commande les 2 bras articulés

![image](https://github.com/anumby-source/jouets/assets/90700891/e1426c87-9bfe-464e-8f0d-8e162db4289f)


up_button     = 2; //  A servo pour la pince
down_button   = 4; //  C  servo_pince
left_button   = 5; // D servo pour la rotation
right_button  = 3; // B servo_rotation

Les 4 servos sont reliés aux broches

int servo_bras = 9; 
int servo_bras2 = 10; 
int servo_rotation = 12; 
int servo_pince = 13; 


Code [ICI](https://github.com/anumby-source/jouets/blob/main/robot-bras/robot-bras.ino)

* [Robots](https://github.com/arnaudrco/visio/wiki/Robots)
* [Jouets pour petits et grands](https://github.com/anumby-source/jouets/wiki)
* [Jouets pour petits](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
* [Jouets arduino](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
* [Réparation de jouets](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
1. [Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)