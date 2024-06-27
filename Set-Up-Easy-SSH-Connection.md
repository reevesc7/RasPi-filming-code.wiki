# Set Up Easy SSH Connection

While the [basic setup](Raspberry-Pi-Basic-Setup) tutorial covered connecting to the Pi via SSH, the command for doing so requires users to remember and type the IP address, username, and password of the Pi every time they want to connect. This can be quite clunky, especially when connecting to multiple Pis.

This tutorial outlines how to set up a single-click SSH connection using Termius, an application available for Windows, macOS, Linux, Android, and iOS. Termius is an SSH platform which can store and manage IP addresses and login credentials for common SSH connections.

Setting up easy SSH connection requires:
* Raspberry Pi with completed [basic setup](Raspberry-Pi-Basic-Setup)
* PC or other Termius-compatible device, either with Wi-Fi of Ethernet capabilities (internet access is also required for installing Termius)
* The Wi-Fi or Ethernet local IP address of the Pi (obtained in basic setup)

---

## Install Termius

1. While using the desired connecting device, on the [Termius website](https://termius.com/), select `SIGN UP` and follow the instructions to create an account.
2. In the web interface, select `Get the apps`, and download the appropriate installer for the connecting device.
3. Once Termius is installed, run it and log in, using your previously created Termius account.

## Create a host profile

1. Select `Hosts` in the left sidebar of Termius, and select `NEW HOST` in the top bar.
2. Create a new host profile for the Pi:
    * Enter the IP address of the Pi in the `Address` field.
    * Enter the username of the Pi in the `Username` field.
    * Enter the password ofteh Pi in the `Password` field.
    * In the `Label` field, enter a recognizable name for the Pi, which will be the name Termius displays for the host profile.
3. Test the host profile by double clicking on it in the `Hosts` section of the main interface. Termius should open an SSH terminal interface connected to the Pi without requiring a password.

## Next: [Install Video Recording Scripts](Install-Video-Recording-Scripts)

## Previous: [Raspberry Pi Basic Setup](Raspberry-Pi-Basic-Setup)