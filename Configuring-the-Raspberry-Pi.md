You may want to add more programs to your Pi or have the DrinkBot do something more (adding lights, motors, sensors, etc. ).  Here are some notes on getting into the Pi to get some more functionality. 

1. Set up your Wifi by entering the username and pw. There are several ways to do this, but the simplest is to connect a monitor and keyboard to your pi and enter them through the GUI. If you don't have this option, you can do this by altering the wpa_supplicant.config file on your sd card, [details here.](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)

## **How to connect to your Pi remotely (without connecting a monitor, keyboard, and mouse):**
There are two ways to connect to a Pi, through SSH or through VNC.  SSH will allow you in via command line interface (text only) and VNC will allow you to use the Raspbian OS' GUI.  Here are some tutorials on how to do this:

* **[Remote Access via SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/windows.md)**
* **[Remote Access via RealVNC](https://www.raspberrypi.org/documentation/remote-access/vnc/)**

NOTE: In both cases you'll need to know your Pi's IP address. There's a useful app called 'Fing' that will scan for all devices on your network. 



How to add programs to the Raspbian OS
Since the 