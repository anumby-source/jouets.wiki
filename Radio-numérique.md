Comment réaliser une radio numérique ?

<img width="682" height="473" alt="image" src="https://github.com/user-attachments/assets/f8430b00-d08f-46ee-a6c0-8f6efbeebdc3" />


<img width="131" height="352" alt="image" src="https://github.com/user-attachments/assets/10711866-55fd-4d19-82c7-9448ebcfc474" />



<img width="643" height="325" alt="image" src="https://github.com/user-attachments/assets/8f62b832-89d3-4db2-a6e9-33c7aa22b62f" />


RTL2838 DVB-T

sudo apt-get install rtl-sdr

rtl_test

sudo nano 20.rtlsdr.rules


SUBSYSTEM=="usb", ATTRS{idVendor}=="0bda", ATTRS{idProduct}=="2838", GROUP="adm", MODE="0666", SYMLINK+="rtl_sdr"

# reference

https://medium.com/poka-techblog/a-newbies-guide-to-software-defined-radios-on-kali-linux-part-1-fun-with-fm-radios-3a3589b78608