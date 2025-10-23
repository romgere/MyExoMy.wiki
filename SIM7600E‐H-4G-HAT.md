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

## Send / Receive SMS

```
// Set SMS center (SFR) (already set, by phone maybe ?)
AT+CSCA="+33609001390"

// Set the SMS mode to TEXT;
AT+CMGF=1

// Set recipient
AT+CMGS="+33699598039"
> Message + "1A" (is the key value of "CTRL+Z") to send
```

How to read & delete SMS : https://www.diafaan.com/sms-tutorials/gsm-modem-tutorial/at-cmgl-text-mode/

## Configure 4G connection on Raspberry Pi

First you need to set APN & switch to LTE (4G) mode : 
```
# Replace "sl2sfr" by your provider APN
AT+CGDCONT=1,"IP","sl2sfr"
# Set LTE mode
AT+CNMP=38
```

### ECM Mode

ℹ️ This mode seems the easier to use, but by switching to this mode, there's no USB interface for AT or GPS (ex: `/dev/ttyUSB1` does not exist, where in RNDIS mode, it can be used to read GPS informations)

Switch to mode "ECM" USB mode ([see](https://timharbakon.com/sim7600x-4g-usb-modem-macos-configuration/#usb-mode-management)) : 
`AT+CUSBPIDSWITCH=9018,1,1`

Wait for the SIM7600 to reboot.

Ensure there's an "usb0" device : 
`ifconfig -a`
<img width="800" height="585" alt="image" src="https://github.com/user-attachments/assets/37db304d-6eba-415b-9ff1-02c4e830bd8a" />

Run the following commands :
```
sudo dhclient -v usb0
sudo route add -net 0.0.0.0 usb0
```
_(You can add those commands to `/etc/rc.local` file to make the connection boot at Raspberry startup)_

Test the connection :
`ping -I usb0 google.fr`


### RNDIS mode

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
⚠️ For some reason, switching to "GSM only" mode make the i2c port no longer working on the Raspberry 

Disabled connection (Set mode to "GSM only") :
`AT+CNMP=13`

Enable connection (Set mode to "LTE only") :
`AT+CNMP=38`

Check 4g connection :

`ping -I wwan0 google.fr`

Or

`AT+CEREG?`: `0,1` means LTE OK.

Alternative : 
```
# set GSM mode
AT+COPS=0,1,"SFR",0
# set LTE mode
AT+COPS=0,1,"SFR",7
```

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

## Get Mobile signal quality

### With AT Command 
[AT+CSQ?](https://m2msupport.net/m2msupport/atcsq-signal-quality/)

`AT+CSQ`
```
+CSQ: 31,99                                                                                              
                                                                                                      
OK
```     

### With `qmicli`
Work only if SIM7600 mode is RNDIS ? 

```bash
sudo apt install libqmi-utils
sudo qmicli -d /dev/cdc-wdm0 --nas-get-signal-info
```

```
RSSI: '-63 dBm'
RSRQ: '-11 dB'
RSRP: '-95 dBm'
SNR: '20.2 dB'
```

## Mode

### NDIS driver for Internet access (9001 mode)

This method must depend on the Linux system and is suitable for application scenarios that need to be developed using Linux network socket programming. After loading the driver into the kernel, connect the SIM7600 to the motherboard with a USB cable. After the SIM7600 is turned on, the wwan0 network can be recognized. port, you can access the Internet through this network port. The bottom layer of this method depends on the USB virtual serial port of SIM7600. This dial-up method can obtain the IP provided by the public operator, and the network speed is faster.

### RNDIS (9011 mode)

RNDIS refers to Remote NDIS. The implementation of RNDIS based on USB is TCP/IP over USB, which is to run TCP/IP on the USB device, making the USB device look like a network card. This method only needs simple configuration, the motherboard will recognize the USB0 network card, and quickly obtain the USB0 network card and module or the operator's IP network access; RNDIS network speed is relatively fast, which is one of the most commonly used dial-up methods.

### ECM (9018 mode)

These two are the "NDIS" standard under Linux. ECM is the abbreviation of the Ethernet Networking Control Model. ECM meets the requirements of the CDC on USB. The data call established through standard CDC-ECM is routed through the router, and the obtained IP address is a private IP such as 192.168; if the kernel supports this way, no additional driver is required. All data interacting with the module through the USB bus is constrained by relevant protocols and standards, and the module reaches the module through the USB hardware to complete the interaction with the Linux motherboard.

### PPP dial-up

This method must depend on the Linux system and is suitable for application scenarios that need to be developed using Linux network socket programming. After configuring and running the relevant scripts, connect the SIM7600 with a USB cable. After the SIM7600 is powered on, dial up the pppd script to identify it. To the ppp0 network port, you can access the Internet through this network port and obtain the operator's IP. The bottom layer of this method depends on the USB virtual serial port of SIM7600.

### AT command uses encapsulated TCP, MQTT, HTTP(S)

This method is suitable for microprocessors with limited resources, such as MCU, or for application scenarios with a relatively small amount of data, such as uploading sensor data to servers, cloud platforms, etc. through http(s), MQTT. If the network application is not complicated and the amount of data is relatively small (such as transmitting sensor data to the server and receiving control commands from the server), the function can be quickly used by using AT commands. 


## Change frequence

SIM7600 default is :
```
+CNBP: 0x0002000000400183,0x000007FFFFDF3FFF,0x000000000000003F
```
(result of `AT+CNBP?`)


I personally update to :
```
AT+CNBP=0Xffffffff7FFFFFFF,0x000007FFFFDF3FFF,0x000000000000003F
```
It increase my connection speed from  \~20-25 MB/s to \~60 MB/s


## GPS

### AT Command 

https://m2msupport.net/m2msupport/atcgpsinf-get-current-gps-location-info/

Get GPS position :
```
AT+CGPS=1
AT+CGPSINFO
# to enable GPS by default on boot
AT+CGPSAUTO=1
```

Response : 
```
+CGPSINFO: 4829.295441,N,00210.804775,E,161025,094818.0,78.7,0.0,62.7           
```

Can be parse with "," as separator :

1. Latitude
2. Longitude
3. Day
4. Time
5. Altitude
6. Speed
7. Navigation Angle

### "Live" feed `/dev/ttyUSB1` ("NDIS" mode only?) : 

```
cat /dev/ttyUSB1
```

Prints GPS info continuously : 

```
$GPRMC,100955.00,A,4829.295161,N,00210.803611,E,0.0,214.9,161025,2.1,W,A,V*58
# Or
$GPGGA,102825.00,4829.298098,N,00210.804624,E,1,09,1.0,73.6,M,48.0,M,,*5C
```

- GPRMC format : https://docs.novatel.com/OEM7/Content/Logs/GPRMC.htm
- GPGGA format: https://www.gpsworld.com/what-exactly-is-gps-nmea-data/

Other format can be found... ([GNGNS](https://receiverhelp.trimble.com/alloy-gnss/en-us/NMEA-0183messages_GNS.html), ...)

Great trame explanation (French) : https://si.blaisepascal.fr/1t_trame-gps-nmea/

- GGA : pour GPS Fix et Date,
- GLL : pour Positionnement Géographique Longitude – Latitude,
- GSA : pour DOP et satellites actifs,
- GSV : pour Satellites visibles,
- VTG : pour Direction (cap) et vitesse de déplacement (en nœuds et km/h),
- RMC : pour données minimales exploitables spécifiques.