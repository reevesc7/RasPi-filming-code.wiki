[Home](https://github.com/reevesc7/RasPi-filming-code/wiki)<BR>
Next: [Set up Easy SSH connection](Set-Up-Easy-SSH-Connection)

---

For this tutorial, the Raspberry Pi remains headless (i.e., without monitor or keyboard and mouse connected).

Basic setup requires:
* Raspberry Pi
* Raspberry-Pi-compatible power supply
* micro SD card
* micro SD card reader (compatible with the PC you use for setup)
* Raspberry-Pi-compatible camera module with ribbon cable
* either a Wi-Fi router or Ethernet cable (with adapters, as needed), depending on whether the final setup will use wired or wireless connections
* PC, with either Wi-Fi of Ethernet capabilities (internet access is also required for installing Raspberry Pi Imager)

It is also recommended to use a case designed for the Pi model you are using, perhaps with a spot to mount the camera module. For more advanced Pi modules, it is recommended to use a fan and heatsinks as well.

See the [materials list](Materials-List) for more details.

---

## Install Raspberry Pi OS

1. On a PC with internet connectivity, download and install the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) from the Raspberry Pi Foundation.
2. Connect the micro SD card to the PC, ensuring the PC recognizes the card as a drive.
3. Run the Imager.
4. Select `RASPBERRY PI OS (32-BIT)` in the Operating System menu.
5. Select the connected micro SD card in the Storage menu.
6. Click `Next`, then `Edit Settings` when asked to use OS customization.
7. Edit the settings:
    * Check the `Set username and password` box, and enter in a desired username and password for the Pi.
    * If connecting via Wi-Fi, check the `Configure Wireless LAN` box, and set the SSID (name) and password to those of the Wi-Fi network. Make sure the `Wireless LAN country` field matches your country (e.g., US for United States, GB for Great Britain).
    * Switch to the services tab, check the `Enable SSH` box, and select `Use password authentication`.
8. Click `Save`, then `Yes` to apply the OS customization settings, and finally `Yes` to begin installing.
9. Once the install is finished, disconnect the micro SD card from the PC.

## Assemble and Power the Pi

1. Insert the programmed micro SD card into the port on the Pi, ensuring the metal contacts on the card are facing the metal contacts in the port.
2. Locate the camera port (labeled `CAMERA` on some Pi models), and carefully pull out the black, plastic lock.
3. Insert the camera's ribbon cable into the camera port, ensuring the metal contacts of the cable are facing the metal contacts in the port. Make sure the cable is pushed all the way in to the port and is straight before re-engaging the lock.
4. If using a case, insert the Pi into the case. If the case comes with a fan or heatsinks, use the instructions for the case to attach them.
5. Thread the the cable through any openings in the case if needed, and attach the camera to the end of the cable, again ensuring that the metal contacts are facing each other and the cable is fully inserted and straight.
6. Plug the power supply into an electrical socket, and connect it to the Pi's power port (labeled `PWR IN`). If the power supply has a switch or button, ensure it is in the ON position.
7. The Pi should begin booting up. The LEDs on it will being flashing, and if a fan is connected it should begin spinning.

## Remote Access

Once booted up, the Pi should automatically connect to the Wi-Fi network specified in the OS customization settings. If no Wi-Fi network was specified, an Ethernet cable is required to connect to the Pi.

#### If using Wi-Fi connection

1. With a PC, connect to the Wi-Fi network the Pi is connected to.
2. Determine the local IP address of the router:
    * On Windows, open the Command Prompt, and enter `ipconfig`. In the `Wireless LAN adapter Wi-Fi` section, find the address labeled `Default Gateway`.
    * On macOS, open the Terminal, and enter `netstat -nr | grep default`. Find the address labeled `Default`.
    * On Linux, open the Terminal, and enter `ip route show default`. Find the address labeled `default via`.
3. In an internet browser window, enter the local IP address of your router, and log in using the router's username and password.
4. In the router's web interface, find the network map, which should display the Pi connected remotely. Find the Pi's IP address here.

#### If using direct Ethernet connection

1. Connect the Pi to the PC via an Ethernet cable, using adapters where necessary.
2. Determine the local IP address of the Pi:
    * On Windows, ...

#### Connect (optional)

Once the IP address of the Pi has been found, it can be connected to by opening a terminal (Terminal on macOS/Linux, Command Prompt on Windows) and entering `ssh <Pi username>@<Pi IP address>` (replacing bracketed arguments with your Pi's information), followed by the password for the Pi. However, this connection is not necessary: only the IP address, username, and password of the Pi are needed for the next step.

*Note, a Pi can be shut down by entering `sudo shutdown -h now` into an SSH terminal connected to the Pi. Once the lights on the Pi stop blinking, it is safe to cut off power from the Pi. An unpowered Pi can be booted up again by powering it.*

---

Next: [Set up Easy SSH connection](Set-Up-Easy-SSH-Connection)