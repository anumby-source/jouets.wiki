8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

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

