8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s) 

# [INMP441](https://github.com/arnaudrco/CROUS-micro-python/wiki/INMP441)

INMP441 avec un module bluetooth

# amplificateur

pour réaliser une boucle pour écouter le micro et sortir sur un haut parleur : je réalise une boucle de lecture du micro vers l'ampli MAX9837 en reliant la sortie SD est reliée à l'entrée Din de l'ampli, MAX LRC <> WS INMP, MAX  B  <> SCK 

<img width="599" height="444" alt="image" src="https://github.com/user-attachments/assets/847dbdf6-cd1b-4356-8a72-f25bb342a41d" />

la boucle

<img width="1024" height="408" alt="image" src="https://github.com/user-attachments/assets/06cbff66-08e7-4074-a5d7-a683ce2913b7" />

la bibliothèque "pschatzmann" est bien documentée  https://github.com/pschatzmann/arduino-audio-tools

# microphone INMP441 sur prise jack

Comment enregistrer ou transmettre avec un microphone ? il existe des micros de très grande fidélité ; pour tester je branche un microphone sur une sortie jack PCM5100 en utilisant un esp32c3 "super mini"

<img width="838" height="731" alt="image" src="https://github.com/user-attachments/assets/6917b96a-6ecc-4b7a-a901-e427ad687cb3" />

* I2S_BCK_IO      0         // Serial clock (SCK)
* I2S_WS_IO       1         // Word select (WS)
* I2S_DATA_IN_IO  2         // Serial data (SD)

Pour microphone 

L/R mis à Vcc

Pour jack PCM5100 l'entree DIN est branchée sur la sortie microphone SD ; le code affiche les données 

[CODE](https://github.com/anumby-source/jouets/blob/main/inmp441/README.md)

# Réception bluetooth
 
un nouveau périphérique "my music" pour envoyer un son audio sur une prise jack 

<img width="249" height="328" alt="image" src="https://github.com/user-attachments/assets/29a3d41a-9778-4663-8314-1f28cf3a3e3c" />

voici le montage avec 2 composants esp32 et un lecteur PCM5100 soudé sur un connecteur femelle

<img width="644" height="554" alt="image" src="https://github.com/user-attachments/assets/bfb2782a-65ba-4758-abd0-3cf22bb7e120" />

le montage est réalisé en montant male <> femelle

<img width="310" height="314" alt="image" src="https://github.com/user-attachments/assets/35eb8d4b-0b39-405d-8306-2b49f69c2e07" />


ESP Pin	I2S Signal	PCM5102 Pin
* GPIO15	LRCK	LRCK
* GPIO2	DATA	DIN
* GPIO4	BCK	BCK

[CODE](https://github.com/anumby-source/jouets/tree/main/a2dp-i2s)

https://github.com/pschatzmann/arduino-audio-tools

## réglage du son

avec la bibliothèque audio  

    audio.setVolume(6); // 0...21

le réglage n'est pas linéaire ; pschatzmann propose un réglage exponentiel ; le wiki est très bien fait 

<img width="399" height="301" alt="image" src="https://github.com/user-attachments/assets/b3bb19bd-31e8-447a-b737-c67125bd4550" />

https://github.com/pschatzmann/ESP32-A2DP/wiki/Volume-Control


# Transmission de la voix

<img width="328" height="235" alt="image" src="https://github.com/user-attachments/assets/d18f3856-bddb-4198-84ea-6cdc87a00f82" />

utilisation du micro INMP441

<img width="438" height="514" alt="image" src="https://github.com/user-attachments/assets/964b4909-d179-4b77-9d66-6e7287c7a3e8" />

https://www.instructables.com/ESP32-Mic-Testing-With-INMP441-and-DumbDisplay/

## génération de code avec IA

Solution : ESP32 en périphérique Bluetooth (BLE ou A2DP)
1. Configurer l'ESP32 :
    - Lire l'audio de l'INMP441 (I2S).
    - Transmettre l'audio via Bluetooth (BLE ou A2DP).
2. Smartphone :
    - Recevoir l'audio et le lire.

Exemple avec ESP32 et Bluetooth Classic (A2DP)
L'ESP32 envoie l'audio en Bluetooth vers le smartphone (comme un microphone Bluetooth).

Code Exemple (ESP32 + A2DP)

#include <BluetoothA2DPSource.h>
#include <driver/i2s.h>

BluetoothA2DPSource a2dp_source;
const char* ssid = "ESP32-Audio";

void setup() {
  // Config I2S (INMP441)
  i2s_config_t i2s_config = {
    .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_RX),
    .sample_rate = 44100,
    .bits_per_sample = I2S_BITS_PER_SAMPLE_16BIT,
    .channel_format = I2S_CHANNEL_FMT_ONLY_LEFT,
    .communication_format = I2S_COMM_FORMAT_I2S,
    .intr_alloc_flags = ESP_INTR_FLAG_LEVEL1,
    .dma_buf_count = 8,
    .dma_buf_len = 1024,
  };

  i2s_pin_config_t pin_config = {
    .bck_io_num = GPIO_NUM_18,   // SCK
    .ws_io_num = GPIO_NUM_25,    // WS
    .data_out_num = GPIO_NUM_26, // SD
  };

  i2s_driver_install(I2S_NUM_0, &i2s_config, 0, NULL);
  i2s_set_pin(I2S_NUM_0, &pin_config);

  // Config A2DP
  a2dp_source.start(ssid, i2s_read);
}

void loop() {
  // L'audio est transmis en Bluetooth
}


Smartphone
1. Active le Bluetooth.
2. Recherche "ESP32-Audio" et connecte-toi.
3. Utilise une app audio (ex : "SoundSource" sur iOS/Android) pour écouter.

Alternative : BLE avec app dédiée
Si A2DP ne fonctionne pas, utiliser BLE pour envoyer l'audio à une app spécifique (ex : "BLE Microphone" sur Play Store).

# Comprendre le bus I2S

Il faut disposer d'un oscilloscope  ; pour les 3 signaux SD ( serial data ) SCK ( horloge ) et WS ( mots transmis ) le signal a une fréquence de 174 KHz et seulement de 17 KHz pour WS 

<img width="780" height="585" alt="image" src="https://github.com/user-attachments/assets/05c739e7-9737-4111-96fd-da07be4f98d5" />

Lire [comprendre-le-fonctionnement](https://github.com/arnaudrco/exemples/wiki/Webradio#comprendre-le-fonctionnement)

