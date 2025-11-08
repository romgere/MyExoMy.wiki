Start from a fresh Raspberry installation (see ["Install an operating system"](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system)).


**Enable Camera, SSH and I2C**
run `sudo raspi-config` & ensure Camera, SSH & I2C are enable.

**Ensure OS is up to date**
`sudo apt-get update && sudo apt-get full-upgrade`

**Install some basic tools**
```bash
sudo apt-get install nano wget curl 

# This is needed to build some npm deps
sudo apt-get install make g++

# install minicom & cu (use to send AT command to SIM76000)
sudo apt-get install minicom cu
```

**Install Node.js 20**

```bash
# install node
curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install nodejs -y
npm install yarn -g
```

Verify node is correctly installed
```bash
$ node -v
v20.19.1
```

**Install & enable corepack**
```bash
npm install -g corepack
corepack enable
```

**get Source Code**

```bash
cd ~
git clone https://github.com/romgere/MyExoMy.git
```

**Install project dependencies**
```bash
cd ~/MyExoMy/
corepack install
yarn install
```

**Make sure pigpiod service is enable**

```bash
sudo systemctl enable pigpiod.service
```

## Install Rover App as service (auto-start)

Create `/etc/systemd/system/rover.service` file with following content : 

```
[Unit]
Description=MyExoMy - Rover application service
[Service]
PIDFile=/tmp/rover_app-99.pid
User=[your usernam]
Group=[your group]
Restart=always
KillSignal=SIGQUIT
WorkingDirectory=/home/jmestres/MyExoMy/packages/RoverApp/
ExecStart=yarn start
[Install]
WantedBy=multi-user.target
```

That's it !

Now your can :
- Start your rover: `sudo service rover start`
- Stop your rover: `sudo service rover stop`
- enable auto start: `sudo systemctl enable rover.service`
- enable auto start: `sudo systemctl disable rover.service`

Get service logs :
- `sudo journalctl -u rover.service`
- `sudo journalctl -fu rover.service` (for real time log "follow")

ℹ️ If you're making update to the `rover.service` you'll need to run `sudo systemctl daemon-reload` to reload the new file.

## Tips

Edit source files from raspberry directly on your computeur :

```bash
apt-get install sshfs
cd
mkdir pi_home
sshfs -o allow_other,default_permissions pi@xxx.xxx.xxx.xxx:/home/pi pi_home/ # replace xxx.xxx.xxx.xxx by your raspberry address
cd pi_home/MyExoMy #Open this folder in your IDE
```