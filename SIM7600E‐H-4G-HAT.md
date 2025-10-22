Various resources about SIM7600E-H 4G HAT.

https://www.waveshare.com/wiki/SIM7600E-H_4G_HAT

## Send AT command

Install `minicom` : 
`sudo apt-get install minicom`

Connect to the board :
`minicom -D /dev/ttyS0`

See [here for a list of some useful commands](https://www.waveshare.com/wiki/SIM7600E-H_4G_HAT#Common_AT_Command)

## Enable/Disabled 4G connection

Ensure you configured NDIS dial up & self starting: https://www.waveshare.com/wiki/NDIS_dial-up_and_self-starting

Disabled connection (Set mode to "GSM only") :
`AT+CNMP=13`

Enable connection (Set mode to "LTE only") :
`AT+CNMP=38`

Check 4g connection :
`ping -I wwan0 google.fr`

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
