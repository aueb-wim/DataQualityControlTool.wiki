# Linux

## **Prerequisites**

- Ubuntu 18.04 or newer
- docker version 19 or newer
- docker-compose 1.22 or newer

**Note**: The User **MUST** be in the user group `docker`. Do do that: ([check with the Docker official guide "Post-installation steps for Linux"](https://docs.docker.com/engine/install/linux-postinstall/)

1. To create the docker group and add your user:
Create the docker group.
```shell
 sudo groupadd docker
```
2. Add your user to the docker group.
```shell
 sudo usermod -aG docker $USER
```
3. Log out and log back in so that your group membership is re-evaluated.

   If testing on a virtual machine, it may be necessary to restart the virtual machine for changes to take effect.

   On a desktop Linux environment such as X Windows, log out of your session completely and then log back in.

   On Linux, you can also run the following command to activate the changes to groups:

```shell
 newgrp docker 
```


### **Installation through deb file**

First download the proper deb package for your system version(currently the deb packages are for **ubuntu 16.04, 18.04 and 20.04**) then install the deb package in terminal by giving the below command (The deb file can be ):

```shell
sudo apt-get update
sudo dpkg -i path_to_deb_file
```

```shell
Selecting previously unselected package mipqctool.
(Reading database ... 32232 files and directories currently installed.)
Preparing to unpack mipqctool_4.0_amd64_ubuntu_20.04.deb ...
Unpacking mipqctool (4.0) ...
dpkg: dependency problems prevent configuration of mipqctool:
 mipqctool depends on python3-tk; however:
  Package python3-tk is not installed.
 mipqctool depends on libcairo2; however:
  Package libcairo2 is not installed.
 mipqctool depends on libpango-1.0-0; however:
  Package libpango-1.0-0 is not installed.
 mipqctool depends on libpangocairo-1.0-0; however:
  Package libpangocairo-1.0-0 is not installed.
 mipqctool depends on libgdk-pixbuf2.0-0; however:
  Package libgdk-pixbuf2.0-0 is not installed.
 mipqctool depends on libffi-dev; however:
  Package libffi-dev is not installed.

dpkg: error processing package mipqctool (--install):
 dependency problems - leaving unconfigured
Processing triggers for libc-bin (2.31-0ubuntu9.2) ...
Errors were encountered while processing:
 mipqctool
```

If some dependancies haven't been installed succesfully.

```shell
sudo apt-get update --fix-missing
sudo apt-get install -f
```

### **Manual Installation**

Required installed packages for Debian based distros

- python3, python3-pip, python3-tk
- cairo
- Pango
- GDK-PixBuf
- Git

To install the above packages, give in a terminal the below commands:

```shell
sudo apt-get update
sudo apt-get install build-essential python3-dev python3-pip python3-setuptools python3-wheel python3-cffi python3-venv python3-tk libcairo2 libpango-1.0-0 libpangocairo-1.0-0 libgdk-pixbuf2.0-0 libffi-dev shared-mime-info git
```

In a terminal we run:

```shell
git clone https://github.com/HBPMedical/DataQualityControlTool.git
cd DataQualityControlTool
python3 -m venv venv/qctool
source venv/qctool/bin/activate
pip install --upgrade pip
sh install.sh
```

# Windows (with WLS 2)

A native windows version of DQC tool does not exist at the moment, but there is a hybrid solution by taking advantage the Windows Linux Subsystem (`WLS`). The `WLS` allows to run native Linux applications in Windows smootly. Although, currently the Windows 10 and `WLS` does not support Graphical applications out of the box, there are some walk around solutions by using the `GWLS` or the `Xming` software. The good news is that `WLS` version 2 will obtain a native support for Linux GUI applications in the near future, so it won't be necessery to use neither `GWLS` or `Xming`.

## **Prerequisites**

- Windows 10, version 1903 or higher.
- [WLS version 2](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Windows Linux Subsystem).
- Ubuntu 20.03  - Installation through the Microsoft Store.
- [Docker Desktop for WLS](https://docs.docker.com/docker-for-windows/wsl/).
- GWSL app - Installation through the Microsoft Store.
- Xming (an alternative to GWSL - not recommended) - [X server for Windows](https://sourceforge.net/projects/xming/).

Note: The Data Quality Control tool could be run in Windows with WLS 1 without docker client, but it won't have the `data mapping` functionality.

## **Setup WLS**

### Step 1 - Enable the Windows Subsystem for Linux

Open PowerShell as Administrator and run:

```Powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

If you wish to only install WSL 1, you can now restart your machine and move on to Step 6 - Install your Linux distribution of choice

### Step 2 - Check requirements for running WSL 2

To update to WSL 2, you must be running Windows 10.

- For x64 systems: Version 1903 or higher, with Build 18362 or higher.
- For ARM64 systems: Version 2004 or higher, with Build 19041 or higher.
- Builds lower than 18362 do not support WSL 2. Use the Windows Update Assistant to update your version of Windows.

To check your version and build number, select **Windows logo key+ R**, type `winver`, select `OK`.

### Step 3 - Enable Virtual Machine feature

Open PowerShell as Administrator and run:

```Powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

Restart your machine to complete the WSL install and update to WSL 2.

### Step 4 - Download the Linux kernel update package

1. Download the latest package: [WSL2 Linux kernel update package for x64 machines](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)
2. Run the update package downloaded in the previous step. (Double-click to run - you will be prompted for elevated permissions, select ‘yes’ to approve this installation.)

### Step 5 - Set WSL 2 as your default version

Open PowerShell as Administrator and run:

```Powershell
wsl --set-default-version 2
```

### Step 6 - Install Ubuntu 20.04 LTS distribution

1. Open the Microsoft Store and install Ubuntu 20.04 LTS Linux distribution.
2. Set your distribution version to WLS 2

Open PowerShell as Administrator and run:

```Powershell
wsl --set-version Ubuntu-20.04 2
```

The above instuctions are taken from the [Official Microsoft site](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Please, refer to it for more details or troubleshooting.

## **Setup GWLS**

1. Install the application through the Microsoft Store
2. When installing, in Windows Defender Firewall pop up, please check both boxes for Private and Public networks.
3. In GWSL click the `GWSL Distro Tools` and select the previously installed Ubuntu distro and select the Display/audio auto-exporting option.

![GWSL 1](https://github.com/aueb-wim/DataQualityControlTool/blob/master/docs/img/GWSL_1.jpg) ![GWSL 2](https://github.com/aueb-wim/DataQualityControlTool/blob/master/docs/img/GWSL_2.jpg)

4. In the same distro menu, click the `Reboot` option, so the changes would take effect.


## **Setup Xming (case of not using the GWLS)**

1. When installing or running Xming for the first time, in Windows Defender Firewall pop up, please check both boxes, for Private and Public networks.
![Xming, Windows Defender pop up](https://i.stack.imgur.com/8jLEn.png)
2. In the Xming shortcut properties, edit the `target` field by adding ` -ac` at the end. An example of the final string maybe will be like this: `"C:\Program Files (x86)\Xming\Xming.exe" :0 -clipboard -multiwindow -ac`
 ![Xming shortcut properties](docs/img/Screenshot_xming_properties.jpg)

## **Setup of Docker Desktop**

1. Start Docker Desktop from the Windows Start menu.
2. From the Docker menu, select **Settings > General**. 
3. Select `Use WLS2 based engine` check box.
4. Click `Apply & Restart`.
5. When Docker Desktop restarts, go to **Settings>Resources>WLS Integration**. The Docker-WSL integration will be enabled on your default WSL distribution.
6. Add your ubuntu user to the `docker` user group. To do that, open an Ubuntu terminal and give `sudo gpasswd -a $USER docker`

For more details or troobleshooting, please refer to the [official docker webpage](https://docs.docker.com/desktop/windows/wsl/).

## **Installing the DQC tool**

Please refer to the Linux Installation section, ignoring the prerequisites.

## **Running the DQC tool**

1. Start the GWLS (or Xming) from Windows' Start Menu
2. (Case of Xming) Set up the X Server by giving the following command in WLS terminal

```shell
export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0
export LIBGL_ALWAYS_INDIRECT=1
```

3. Launch the application by giving in the Ubuntu terminal the command:

```shell
qctoolgui
```


# MacOS

## Prerequisites

- [Docker Desktop](https://docs.docker.com/desktop/mac/install/)
- HomeBrew Package Manager
- Python 3.6 or newer
- Git
- Pango and libffi packages

For installing `Docker Desktop` please refer to [Official Docker documentation page](https://docs.docker.com/desktop/mac/install/)

To install `HomeBrew` open a terminal and give the following command:

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

For installing the prerequisites packages, in terminal we give:

```shell
brew install python3 pango libffi git
```

## Manual installation

In a terminal we run:

```shell
git clone https://github.com/HBPMedical/DataQualityControlTool.git
cd DataQualityControlTool
python3 -m venv venv/qctool
source venv/qctool/bin/activate
pip install --upgrade pip
sh install.sh
```