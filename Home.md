Welcome to the MyExoMy wiki!

Start your read at [software installation](https://github.com/romgere/MyExoMy/wiki/Software-installation)

## Start the rover

Connect to the rover through ssh & run :
```bash
cd ~/MyExoMy/
yarn start
```

Stop by pressing `CTRL+c`

## Start the control center

### On the rover

Ensure you go through [Software Installation](https://github.com/romgere/MyExoMy/wiki/Software-installation/) first.

Connect to the rover through ssh & run :
```bash
cd ~/MyExoMy/packages/ControlCenter
yarn start
```

Visit http://__YOUR_ROVER_ADDRESS__:4200 in the browser 🚀 


### On another computer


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

**Build & run the Control Center**

```bash
cd ~/MyExoMy/packages/ControlCenter
yarn start
```

Visit http://127.0.0.1:4200 in the browser 🚀 


On any computer you can checkout the repo : 

Install

### Use deployed version

A public version of the "Control Center" application is available on https://rover.mestres.fr.

Feel free to use it with your rover ! It will save you some time 🚀 


## Auto start the rover
When you're ready you can install the rover app as a service on the raspberry & eventually make it auto start.

See [install rover app as service](https://github.com/romgere/MyExoMy/wiki/Software-installation#install-rover-app-as-service-auto-start) for more information.

⚠️ Ensure your rover is all set (run all configuration script) before turning auto start.