8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Comment réaliser soi-même une box TV ? Ma box est en location et tombe souvent en panne. J'ai posé la question à une IA  

<img width="669" height="375" alt="image" src="https://github.com/user-attachments/assets/94ed2132-10ce-4f22-9f82-b4c29d10e444" />

# Logiciel LineageOS

<img width="738" height="306" alt="image" src="https://github.com/user-attachments/assets/8fc0d0a3-2301-42d2-a0a6-14631d3653db" />

https://konstakang.com/devices/rpi4/LineageOS23-ATV/

1. Matériel

[Raspberry Pi](https://github.com/anumby-source/jouets/wiki/Raspberry-Pi)

<img width="411" height="203" alt="image" src="https://github.com/user-attachments/assets/ba8e3bc8-86df-4656-8b00-fa46e81b25b9" />


2. Flash LineageOS 21 Android TVVa sur konstakang.com → Raspberry Pi 4 → lineage-21.0-xxx-rpi-tv.img.gz

Décompresse le .gzFlash avec usbboot + rpiboot si eMMC, ou Raspberry Pi Imager si SDjavascript   git clone --depth=1 https://github.com/raspberrypi/usbboot

    cd usbboot && make
    sudo ./rpiboot   Le CM4 apparaît comme disque. 

Flash l'.img avec BalenaEtcher

4. Premier boot : ∼3min. Branche clavier USB pour setup3. Installer GApps + Widevine pour le StoreLineageOS vient nu. Pour Play Store + Netflix :javascriptadb connect <ip_du_cm4>:5555

    adb root
    adb remountTélécharge : MindTheGapps-14.0.0-arm64-ATV.zip widevine-rpi4.zip sur le GitHub de konstakangFlash via recovery TWRP ou adb sideload :javascriptadb reboot recovery
    adb sideload MindTheGapps.zip
    adb sideload widevine-rpi4.zip
    adb reboot4. Réglages post-installSettings > System > Buttons : mappe ta télécommandeDeveloper options > Force 4K UI si TV 4KSettings > 

Display > HDMI CEC : active si ta carte IO le gèreOverclock léger dans /boot/config.txt :javascript   over_voltage=6
   arm_freq=2000
   gpu_freq=7505. Limites à connaîtreWidevine L3 : Netflix/Prime/Disney+ = 1080p max. Pas de 4K DRMCertif : Certains services détectent que c'est non-certifié. Disney+ bloque parfoisChromecast : Ne marche pas. Utilise Kodi + plugin pour casterBT Audio : Latence si casque BT. Préfère jack ou HDMI6. Apps qui tournent bienYouTube, SmartTube, Kodi, Plex, Emby, RetroArch, Moonlight. Pour myCanal/OCS passe par Kodi + plugin CatchUp.