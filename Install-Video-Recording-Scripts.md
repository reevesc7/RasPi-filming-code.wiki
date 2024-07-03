[Home](https://github.com/reevesc7/RasPi-filming-code/wiki)<BR>
Previous: [Set Up Easy SSH Connection](Set-Up-Easy-SSH-Connection)<BR>
Next: [Record and Retrieve Videos](Record-and-Retrieve-Videos)

---

This tutorial outlines how to download and install the scripts used for video recording in this repository. Basically, this involves cloning this repository in the home directory of the Pi and then running the `setup.sh` script and following the instructions therein.

Installing the video recording scripts requires:
* Raspberry Pi with completed [basic setup](Raspberry-Pi-Basic-Setup) and internet access
* either a Wi-Fi router or Ethernet cable
* PC, with either Wi-Fi or Ethernet capabilities

---

## Download and Install scripts

1. Connect to the Pi via SSH (with either Termius ([easy SSH connection](Set-Up-Easy-SSH-Connection)) or the `ssh` command ([basic setup](Raspberry-Pi-Basic-Setup))).
2. Enter `cd ~` to navigate to the home directory of the Pi.
3. Enter `git clone https://github.com/reevesc7/RasPi-filming-code.git`.\*
    * Enter `ls` to show the contents of the current (home) directory and ensure that `RasPi-filming-code` appears as a listed sub-directory.
4. Enter `sh RasPi-filming-code/setup.sh` to run the setup script. The script will prompt the user to create a custom recording command (see steps 2-4 in next section).

#### \* - In Case Pi Does Not Have Internet Connection

If it is inconvenient or impossible to connect the Pi to the internet, the video recording scripts can be downloaded to a PC with internet connection by entering `git clone https://github.com/reevesc7/RasPi-filming-code.git` in a terminal on the PC while in any directory, then copying the directory to the Pi by entering `scp -r RasPi-filming-code <Pi username>@<Pi IP address>:~/.` and entering the password of the Pi when prompted. This replaces step 3 above.

## Create Custom Recording Command

1. (Skip to step 2 if running `setup.sh`). Enter `sh RasPi-filming-code/addcommand.sh` while in the home directory of the Pi.
2. For `Enter name of command:`, enter a recognizable name for the recording command. This name will later be entered into the terminal to initiate recording.
    * If the name of a existing custom recording command is entered, users will be asked if they want to overwrite the named command, allowing them to adjust the duration of recording of a command after its initial creation.
3. For `Enter duration of recording:`, enter the desired time for which recording will occur ***in seconds***. Using a time which is slightly longer than the actual duration of what will be recorded is recommended.
4. For `Auto record using this command on SSH connection? (y/N/clear)`, different responses will have different effects:
    * Entering `y` or `yes` will make the new custom recording command run automatically whenever the Pi is connected to via SSH. This can be convenient if users will want to run the command every or almost every time they connect to the Pi. (*Note: any running script can be canceled by pressing `ctrl + c`*)
    * Entering `n` or `no` (or pressing enter without any text input) will not set the new custom recording command to run upon new SSH connections. If there is already another custom recording command which already runs upon SSH connection, it will continue to do so.
    * Entering `c` or `clear` will stop any custom recording command from running upon SSH connection. No recording commands will run automatically when users connect to the Pi via SSH.

---

Next: [Record and Retrieve Videos](Record-and-Retrieve-Videos)