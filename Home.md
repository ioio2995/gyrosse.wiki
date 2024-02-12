# Gyrosse WIKI

- [Installing Ubuntu 22](#installing-ubuntu-22)
  - [Prerequisites](#prerequisites)
  - [Steps](#steps)
- [Priority Commands After Installation](#priority-commands-after-installation)
- [Configure automatic updates](#configure-automatic-updates)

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


