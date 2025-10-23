Start from a fresh Raspberry installation (see ["Install an operating system"](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system).


**Enable Camera, SSH and I2C**
run `sudo raspi-config` & ensure Camera, SSH & I2C are enable.

**Ensure OS is up to date**
`sudo apt-get update && sudo apt-get full-upgrade`

**Install some basic tools**
```shell
sudo apt-get install nano wget curl 

# This is needed to build some npm deps
sudo apt-get install make g++

# install minicom (use to send AT command to SIM76000)
sudo apt-get install minicom
```

**Install Node.js 20**

```sh
# install node
curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install nodejs -y
npm install yarn -g
```

Verify node is correctly installed
```shell
$ node -v` should
v20.19.1
```

**get Source Code**

```sh
cd ~
git clone https://github.com/romgere/MyExoMy.git
```


### Tips

Edit source files from raspberry directly on your computeur :

```sh
apt-get install sshfs
cd
mkdir pi_home
sshfs -o allow_other,default_permissions pi@xxx.xxx.xxx.xxx:/home/pi pi_home/ # replace xxx.xxx.xxx.xxx by your raspberry address
cd pi_home/MyExoMy #Open this folder in your IDE
```