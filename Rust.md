8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

# un langage moderne et robuste

Rust = rouille en français ! Un langage robuste, "rustique", qui ne rouille pas 

![image](https://github.com/anumby-source/jouets/assets/90700891/a2aea88b-6c43-4a24-b385-806dec60ef80Z)

c'est actuellement le langage le plus populaire  [most-loved-dreaded-and-wanted](https://insights.stackoverflow.com/survey/2016#technology-most-loved-dreaded-and-wanted)

![image](https://github.com/anumby-source/jouets/assets/90700891/5411a2e5-246c-4424-bd50-c232583cbf6b)

J'ai testé avec une jeune étudiante un [programme-rust-sur-pico](https://github.com/anumby-source/raspberry-pico/wiki#programme-rust-sur-pico)

# apprendre rust

Tout à commencer au Proto. Une jeune étudiante voulait apprendre à programmer. Marc lui conseille de commencer par rust : ce n'est pas drôle mais on s'y est mis tous les 2

![image](https://github.com/anumby-source/jouets/assets/90700891/370a92c0-65ae-49f0-b269-0a61ea90d626)

J'ai commencé par l'éditeur en ligne [ici](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021) : il suffit de cliquer sur RUN

![image](https://github.com/anumby-source/jouets/assets/90700891/ff963ae1-ec6a-4c02-b6d9-135ac5fe5a1b)

J'ai trouvé plein d'exemples

![image](https://github.com/anumby-source/jouets/assets/90700891/65fe2a29-7152-4747-bcb2-ee20a46a4917)

Marc a donné des références [Rust By Example](https://doc.rust-lang.org/rust-by-example/hello.html) et nous avons commencé ; Rust a une très bonne bibliothèque standard comme le langage C++ et il est complètement multiplateforme.
En revanche contrairement au C++ où les pointeurs nu sont d'usage courant (bien que de moins en moins avec les `shared_ptr` et `unique_ptr`, en Rust bien que disponible il ne sont utilisé que dans des cas extrèmement spécifique (portage d'un bibliothèque C, noyeau de système d'exploitation, ...), et d'un usage moins simple qu'en C++. En revanche la notion de pointeur intelligent existe également avec les `Box<T>`
L'usage des pointeurs nu se fait dans des blocs `unsafe` qui désactivent un certain nombre de verification faites par le compilateur

https://doc.rust-lang.org/rust-by-example/
```rs
fn main() {
    // Statements here are executed when the compiled binary is called.
    // Print text to the console.
    println!("Hello World!");
}
```
 Marc a été plus loin avec ce code ! Il n'y a pas d'age pour venir au Repair café et je suis un contre exemple de retraité actif 
```rs
fn test(age: usize) -> bool {
    age > 64
}

fn main() {
    let age = 32usize;

    if test(age) {
        println!("Retraité");
    } else if age < 24 {
        println!("Étudiant");
    } else {
        println!("Actif");
    }
}
```
Sur le navigateur je tape https://play.rust-lang.org/?version=stable&mode=debug&edition=2021

En cliquant sur RUN deux fenêtres apparaissent : le programme et son exécution. 32 ans = actif !

![image](https://github.com/anumby-source/jouets/assets/90700891/34574c8c-5a61-4bb4-9249-e2ea90a34d21)

## Références pour le rust
 - [The Rust Programming Language](https://doc.rust-lang.org/book/#the-rust-programming-language) des informations très complète sur le rust
 - [Rust By Example](https://doc.rust-lang.org/rust-by-example/) un autre style d'introduction, fait en montrant de nombreux exemples de code
 - [The Embedded Rust Book](https://docs.rust-embedded.org/book/index.html) rust pour les systèmes embarqués
 - [docs.rs](docs.rs) contient la documentation sur beaucoup de bibliothèques de Rust
 - [crates.io](crates.io) contient des informations sur beaucoup de bibliothèques Rust

## Exemples de projets en rust
 - [jeurs](https://github.com/M-Marc-git/jeuxrs) une collection de vieux jeux simples (pong)

![image](https://github.com/anumby-source/jouets/assets/90700891/793c662d-7a1d-4703-9a77-1ceb27988d72)

 - [bevy](https://bevyengine.org/) un moteur de jeu écrit en rust
 - [redoxos](https://www.redox-os.org/) un système d'exploitation type unix écrit en rust

Lire sur le  [site](https://www.repaircafe-orsay.org/reprise-des-activites-dete/)

* [Math](https://github.com/anumby-source/jouets/wiki/Math#musique)
* [piano-pour-adulte-debutant](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki)
* [ Logiciels libres](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
* [Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [Tour PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
* [Installation électrique](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)


aller plus loin avec des [Exemples de montages faciles](https://github.com/arnaudrco/exemples) et le cours micro python de Chris [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/microPython-2.pptx)


[Mots clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

A [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
[Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
[Animations2021](https://github.com/arnaudrco/visio/wiki/Animations-2021)
[Animations2022](https://github.com/arnaudrco/visio/wiki/Animations-2022)
[Animations2023](https://github.com/arnaudrco/visio/wiki/Animations-2023)
[Animations2024](https://github.com/arnaudrco/visio/wiki/Animations-2024)
[Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
B
[Boite à outils](https://github.com/anumby-source/jouets/wiki#%C3%A9tape-1--la-bo%C3%AEte-%C3%A0-outils)
[Boomerang](https://github.com/arnaudrco/exemples/wiki/Boomerang)
C
[Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
[CLIMAT](https://github.com/arnaudrco/visio/wiki/CLIMAT)
[code anumby](https://github.com/anumby-source/developpements_raspberry)
[CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki)
[cymbales électroniques](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
D
[Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
[Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
E
[électricité](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)
[Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
[Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
[Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
F
[Festisol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Festisol](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
G
[Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
[GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
I
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[jardin solaire](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
J
[Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
[Jouets](https://github.com/anumby-source/jouets/wiki)
[Jouets pour petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
[Jouets amusants](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
L
[Logiciels](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
[Low-Tech](https://github.com/arnaudrco/visio/wiki/Low-Tech)
[LUDOMAT](https://github.com/arnaudrco/visio/wiki/LUDOMAT)
[ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
M
[Machine à café](https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-caf%C3%A9)
[Math](https://github.com/anumby-source/jouets/wiki/Math)
[micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
[Mini-Austin-avec-batterie-plomb](https://github.com/arnaudrco/exemples/wiki/Mini-Austin-avec-batterie-plomb)
[Mode-d'emploi](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
[Montages](https://github.com/anumby-source/jouets/wiki/Montages)
N
[nvme](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme)
O
[Olympiade](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
[Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
P
[PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
[Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
[Pico W600](https://github.com/arnaudrco/CROUS-micro-python/wiki/Pico-W600)
[Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
[Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
[python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
R
[Raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki)
[Répéteur WiFi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
[Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
[Robot tournesol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Robot](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie###)
[Rust](https://github.com/anumby-source/jouets/wiki/Rust)
S
[Service Jeunesse](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
[Simulateur](https://github.com/arnaudrco/exemples/wiki/simulateur-de-vol)
[Smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
[Sonnette programmable](https://github.com/anumby-source/jouets/wiki/Sonnette-programmable)
[Status](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
[Stockage](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)
T
[télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
[Tiers Lieu](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
[Tournesol](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
[Transmission](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
V
[Video](https://github.com/arnaudrco/visio/wiki/Video)
[Visio](https://github.com/arnaudrco/visio/wiki/Visio)
Z [Zéro déchet](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)





