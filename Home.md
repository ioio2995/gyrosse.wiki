# Gyrosse WIKI

## Installing Ubuntu 22

### Prerequisites
- A computer compatible with Ubuntu 22
- A USB drive with at least 4 GB of storage
- Stable internet connection

### Steps

1. **Download the Ubuntu 22 ISO Image**
   - Go to the official Ubuntu website: [ubuntu.com](https://ubuntu.com/download)
   - Download the Ubuntu 22 ISO image.

2. **Create a Bootable USB Drive**
   - Insert your USB drive into your computer.
   - Use software like Etcher, Rufus, or dd to create a bootable USB drive with the downloaded ISO image.

3. **Boot from the USB Drive**
   - Restart your computer.
   - During startup, press the key indicated to access the boot menu (often F12, F2, or Delete).
   - Select the USB drive as the boot device.

4. **Install Ubuntu**
   - Once on the welcome screen, select "Install Ubuntu" and press Enter.
   - Choose your language and click "Continue".
   - Select your keyboard preferences and click "Continue".
   - Choose "Install third-party software" if you want to include proprietary drivers and codecs, then click "Continue".
   - Select "Install Ubuntu alongside [your current operating system]" or "Erase disk and install Ubuntu", depending on your preference, then click "Install Now".
   - Choose your time zone and click "Continue".
   - Create a user and password, then click "Continue".
   - Wait for the installation to complete.

5. **Restart**
   - Once the installation is finished, click "Restart Now".
   - Remove the USB drive when prompted.

6. **Initial Setup**
   - Upon first login, follow the instructions to complete the initial setup of your Ubuntu system.

### Priority Commands After Installation

After a fresh installation of Ubuntu, here are some priority commands you might want to execute to configure and update your system:

1. **Update the system:**
   ```bash
   sudo apt update
   sudo apt upgrade
   ```

2. **Install basic packages:**
   ```bash
   sudo apt install build-essential git
   ```

3. **Install additional software (as needed):**
   - For example, if you need a Python development environment, you can install Python and pip:
     ```bash
     sudo apt install python3 python3-pip
     ```


### Configure automatic updates:
1. **If not already installed, install the** `unattended-upgrades` **package by running the following command:**
   ```bash
   sudo apt install unattended-upgrades
   ```

2. **Once the package is installed, you can configure the automatic update settings by editing the** `50unattended-upgrades` **configuration file. You can do this using your preferred text editor, for example vi:**
   ```bash
   sudo vi /etc/apt/apt.conf.d/50unattended-upgrades
   ```

3. **In this file, you will find commented lines with information about configuring automatic updates. You can uncomment and modify these lines according to your needs. For example, you can specify the update sources to monitor and automatically update, the types of updates to install automatically, etc.**

4. **Once you have configured the automatic update settings according to your preferences, save the file and exit the editor.**

5. **Next, activate the automatic updates by running the following command:**
   ```bash
   sudo dpkg-reconfigure --priority=low unattended-upgrades
   ```

6. **Follow the on-screen instructions to confirm and activate the automatic updates.**

This would configure automatic updates on your Ubuntu system using the terminal. Make sure to choose the settings that best fit your needs and usage of the system.

## Configure firewall settings
   - If you are using UFW (Uncomplicated Firewall), you can enable it and allow traffic for necessary services. For example, to enable UFW and allow SSH traffic:
     ```bash
     sudo ufw enable
     ```

## SSH Setup
### Prerequisites
- Ubuntu 22 is installed and running.
- You have access to a terminal on your Ubuntu instance.

### Enabling SSH on Ubuntu
1. **Install the SSH server (if not already installed):**
   ```bash
   sudo apt update
   sudo apt install openssh-server
   ```

2. **Start the SSH service:**
   ```bash
   sudo systemctl start ssh
   ```

3. **Check the status of the SSH service:**
   ```bash
   sudo systemctl status ssh
   ```
   Ensure that the service is running without any errors.
4. **Allow SSH traffic through the firewall:**
   ```bash
   sudo ufw allow from [network/mask] to any port 22
   ```
   Replace [network/mask] with the appropriate network and subnet mask in CIDR notation to allow SSH traffic from specific IP addresses or networks.

Once SSH is enabled, you can connect to your Ubuntu instance remotely using an SSH client.
## RDP init
### Prerequisites
- The Ubuntu 22 instance is installed and running.
- You have the IP address of the Ubuntu instance.

### Setting Up Remote Desktop on Ubuntu
1. Make sure remote desktop is enabled on your Ubuntu instance.
   - Open a terminal on your Ubuntu instance.
   - Run the following command to install the xrdp service (if not already installed):
     ```
     sudo apt update
     sudo apt install xrdp
     ```
   - Restart the xrdp service:
     ```
     sudo systemctl restart xrdp
     ```
2. **Allow XRDP traffic through the firewall:**
   ```bash
   sudo ufw allow from [network/mask] to any port 3389
   ```
   Replace [network/mask] with the appropriate network and subnet mask in CIDR notation to allow XRDP traffic from specific IP addresses or networks.
3. Note down the IP address of your Ubuntu instance.

### Remote Connection from Windows
1. On your Windows computer, open the Remote Desktop client.
   - You can find it by searching for "Remote Desktop" in the Start menu.

2. In the Remote Desktop client window, enter the IP address of your Ubuntu instance in the "Computer" or "Address" field and click "Connect".

3. You may be prompted to accept a security certificate. If so, click "Yes" or "Continue" to proceed.

4. You will then be prompted to enter your Ubuntu credentials. Enter the username and password you configured during the Ubuntu installation.

5. Click "OK" or "Connect" to establish the connection.

6. You should now be connected to your Ubuntu instance using remote desktop. You can now use Ubuntu as if you were physically connected to the computer.

Make sure your firewall allows traffic on the port used by xrdp (typically port 3389) to enable remote connection.

## Upboard
- [UP boards pin controller driver for UP HAT pins.](https://github.com/up-division/pinctrl-upboard)
### install DKMS
```
sudo apt install dkms 
```
Reboot the system before installing the pinctrl driver.
Download the latest deb package from [the release folder](https://github.com/up-division/pinctrl-upboard/releases)

### install deb package
```
sudo dpkg -i pinctrl-upboard_1.1.3_all.deb
```
Reboot the system again before starting to use the 40 pin header functionalities.

### Misc
#### Disabled Console Redirection 
I have also set the bios:
```
Advance > Serial Port Redirect > Console Redirection [Disabled] 
```

### HAT Pins usage information
please refer [UP WiKi for more details](https://github.com/up-board/up-community/wiki/40Pin-Header)

## Vscode
- [Visual Studio Code on Linux](https://code.visualstudio.com/docs/setup/linux)
### install deb package

Installing the .deb package will automatically install the apt repository and signing key to enable auto-updating using the system's package manager. Alternatively, the repository and key can also be installed manually with the following script:
```
sudo apt-get install wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
rm -f packages.microsoft.gpg
```
Then update the package cache and install the package using:
```
sudo apt install apt-transport-https
sudo apt update
sudo apt install code # or code-insiders
```

### Setting VS Code as the default text editor
#### xdg-open

You can set the default text editor for text files (text/plain) that is used by xdg-open with the following command:
```
xdg-mime default code.desktop text/plain
```

#### Debian alternatives system

Debian-based distributions allow setting a default editor using the Debian alternatives system, without concern for the MIME type. You can set this by running the following and selecting code:
```
sudo update-alternatives --set editor /usr/bin/code
```

## Esptool.py
- [Esptool.py Documentation](https://github.com/espressif/esptool/blob/c75054992/docs/en/index.rst)

``esptool.py``, ``espefuse.py`` and ``espsecure.py`` are a complete toolset for working with Espressif chips. They can do a number of things, for example:

* Read, write, erase, and verify binary data stored in flash.
* Read chip features and other related data such as MAC address or flash chip ID.
* Read and write the one-time-programmable efuses.
* Prepare binary executable images ready for flashing.
* Analyze, assemble, and merge binary images.

### Quick Start

Getting started is easy:

1) Install ``esptool.py``:

    ::

        $ pip install esptool

    For detailed instructions, see :ref:`installation`.


2) Connect an Espressif chip to your computer.

3) Run ``esptool.py`` commands. For example, to read information about your chip's SPI flash, run:

    ::

        $ python3 -m esptool -p PORT flash_id

    Replace ``PORT`` with the name of used serial port. If connection fails, see :ref:`troubleshooting`.

## ESP-IDF
- [Standard Toolchain Setup for Linux and macOS](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/get-started/linux-macos-setup.html)

### Install Prerequisites

To compile using ESP-IDF, you need to get the following packages. The command to run depends on which distribution of Linux you are using:
```
sudo apt install git wget flex bison gperf python3 python3-pip python3-venv cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
```

### Get ESP-IDF

To build applications for the ESP32-S3, you need the software libraries provided by Espressif in ESP-IDF repository.

To get ESP-IDF, navigate to your installation directory and clone the repository with git clone, following instructions below specific to your operating system.
```
mkdir -p ~/esp
cd ~/esp
git clone --recursive https://github.com/espressif/esp-idf.git
```
ESP-IDF is downloaded into ~/esp/esp-idf.

### Set up the Tools

Aside from the ESP-IDF, you also need to install the tools used by ESP-IDF, such as the compiler, debugger, Python packages, etc.

```
cd ~/esp/esp-idf
./install.sh esp32s3 # for only ESP32-S3
./install.sh esp32,esp32s2 # for ESP32 and ESP32-S3
./install.sh all # for all target
```

### Set up the Environment Variables

The installed tools are not yet added to the PATH environment variable. To make the tools usable from the command line, some environment variables must be set. ESP-IDF provides another script which does that.

In the terminal where you are going to use ESP-IDF, run:
```
. $HOME/esp/esp-idf/export.sh
```

Note the space between the leading dot and the path!

If you plan to use esp-idf frequently, you can create an alias for executing export.sh:

1. Copy and paste the following command to your shell's profile (.profile, .bashrc, .zprofile, etc.)
```
alias get_idf='. $HOME/esp/esp-idf/export.sh'
```
2. Refresh the configuration by restarting the terminal session or by running source [path to profile], for example, source ~/.bashrc.

Now you can run get_idf to set up or refresh the esp-idf environment in any terminal session.

Technically, you can add export.sh to your shell's profile directly; however, it is not recommended. Doing so activates IDF virtual environment in every terminal session (including those where IDF is not needed), defeating the purpose of the virtual environment and likely affecting other software.


## DualShock 4

### install deb package
```
sudo apt install jstest-gtk
````
### Connect 
First, ensure that Bluetooth is enabled on your computer.

1. Open the Bluetooth settings on your system. You can do this by clicking on the Bluetooth icon in the menu bar or by accessing system settings and then selecting Bluetooth.

2. Make sure the DualShock 4 controller is in pairing mode. To do this, press and hold the PlayStation button and the Share button (the button to the left of the touchpad) simultaneously until the light bar on the front of the controller starts flashing rapidly.

3. In the Bluetooth settings, search for available devices. The DualShock 4 controller should appear in the list.

4. Select the DualShock 4 controller from the list of available devices and click "Pair" or "Connect".

5. Once the pairing is successful, the light bar on the controller should remain lit steadily, indicating that it is successfully connected to your computer.

6. You can now use your DualShock 4 controller to play games or for other applications that support game controllers on Ubuntu.

If you encounter any issues during this process, make sure that your Bluetooth adapter is supported by Ubuntu and that the necessary drivers are installed. You can also try restarting your computer or resetting the DualShock 4 controller by using a small pin to press the reset button located on the back of the controller.

## Camera
### install deb package

```
sudo apt install cheese
````

# ROS 2 Iron
- [ROS 2 Documentation: Iron](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debians.html)

## Install Prerequisites
 
### Set locale

Make sure you have a locale which supports UTF-8. If you are in a minimal environment (such as a docker container), the locale may be something minimal like POSIX. We test with the following settings. However, it should be fine if you’re using a different UTF-8 supported locale.
```
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```

### Enable required repositories

You will need to add the ROS 2 apt repository to your system.

First ensure that the Ubuntu Universe repository is enabled.
```
sudo apt install software-properties-common
sudo add-apt-repository universe
```
Now add the ROS 2 GPG key with apt.
```
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```
Then add the repository to your sources list.
```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

### Install development tools

If you are going to build ROS packages or otherwise do development, you can also install the development tools:
```
sudo apt update && sudo apt install ros-dev-tools
```

Install ROS 2

Update your apt repository caches after setting up the repositories.
```
sudo apt update
```
ROS 2 packages are built on frequently updated Ubuntu systems. It is always recommended that you ensure your system is up to date before installing new packages.
```
sudo apt upgrade
```
Desktop Install (Recommended): ROS, RViz, demos, tutorials.
```
sudo apt install ros-iron-desktop
```
