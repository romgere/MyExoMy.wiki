Various resources about SIM7600E-H 4G HAT.

https://www.waveshare.com/wiki/SIM7600E-H_4G_HAT
https://timharbakon.com/sim7600x-4g-usb-modem-macos-configuration/

## Send AT command

Install `minicom` : 
`sudo apt-get install minicom`

(Note: to quit minicom do `CTRL+a` + `x`)

Connect to the board :
`minicom -D /dev/ttyS0`

See [here for a list of some useful commands](https://www.waveshare.com/wiki/SIM7600E-H_4G_HAT#Common_AT_Command)

## Configure 4G connection on Raspberry Pi

Ensure you configured NDIS dial up (Don't do the "self starting" part):
https://www.waveshare.com/wiki/NDIS_dial-up_and_self-starting

Configure the "Goonline/simcom-cm" bin as service : 

`sudo touch /etc/systemd/system/4g.service`

Put the following content in the new file : 
```
[Unit]
Description=4g connexion service (SIM7600E‐H Goonline/simcom-cm binary)
[Service]
PIDFile=/tmp/4g-service-99.pid
Restart=always
KillSignal=SIGQUIT
ExecStart=/home/jmestres/SIM8200_for_RPI/Goonline/simcom-cm
[Install]
WantedBy=multi-user.target
```

Enable service : 
`sudo systemctl enable 4g.service`

Then, run the following : 
```shell
sudo mkdir -p /usr/share/udhcpc/
sudo cp ~/SIM8200_for_RPI/Goonline/default.script /usr/share/udhcpc/
```
This will ensure connection can be restored when turning LTE on/off (otherwise, the "Goonline" program need to be re-run)


## Enable/Disabled 4G connection

Disabled connection (Set mode to "GSM only") :
`AT+CNMP=13`

Enable connection (Set mode to "LTE only") :
`AT+CNMP=38`

Check 4g connection :

`ping -I wwan0 google.fr`

Or

`AT+CEREG?`: `0,1` means LTE OK.

## SSH Tunnel

Given 4g device does not have public IP address, we need a to establish an SSH tunnel in order to be able to reach our Rover end-points.
_Note: VPN could be an alternative to SSH tunnel._

Free SSH Tunnel provider : 
- https://docs.srv.us/
- https://localhost.run/

### srv.run
- You will need a GitHub account
- Ensure your rover can connect to Github with an SSH key (https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- Run the following command `ssh romgere@srv.us -R 1:localhost:3000 -R 2:localhost:3001`
- Rover end points can now be reach by using https://romgere.gh.srv.us/ ("main" api) and https://romgere--2.gh.srv.us/ (camera stream)
