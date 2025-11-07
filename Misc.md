## Issue with wifi WPA3 on raspberry

Edit network settings : 
`nano /etc/wpa-supplicant/wpa-supplicant.conf`
replace `key_mgmt=WPA-PSK` by `key_mgmt=WPA-PSK-SHA256`


Edit dhcpcd.conf (`nano /etc/dhcpcd.conf`) & ensure it looks like this : 
```
SSID __MY_WIFI_SSID___
#static ip_address=192.168.1.5/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1
#static domain_search=192.168.1.1
noipv6
```

Then restart wifi :

```
sudo systemctl restart wpa_supplicant.service
sudo systemctl restart dhcpcd.service
```

## IMX219-160 IR CUT Camera

https://www.waveshare.com/wiki/IMX219-160_IR-CUT_Camera

### Software Configuration

`sudo nano /boot/config.txt`

Add following lines at the end of the file : 
```
camera_auto_detect=0
dtoverlay=imx219
```

## Tuning File

If the output image of the camera is not ideal after using the default tuning file, the user can adjust the image by calling the custom tuning file : 

`--tuning-file /usr/share/libcamera/ipa/rpi/vc4/imx219_noir.json`

In the rover config add `additionnalArgs` into `camera` : 

```json
{
  "camera": {
    "additionnalArgs": ["--tuning-file", "/usr/share/libcamera/ipa/rpi/vc4/imx219_noir.json"]
  },
}
```


### Test

`vcgencmd get_camera`  should return : 

```
supported=1 detected=1, libcamera interfaces=0
```

Run `sudo libcamera-hello -t 0`  to ensure camera is correctly configured (should see some fps, CTRL+C to quit)

## /boot/config.txt

```
[all]
dtoverlay=vc4-kms-v3d
dtparam=i2c_arm=on
gpu_mem=128
enable_uart=1


camera_auto_detect=0
dtoverlay=imx219

# Allow connecting 4G hat to USB-C
otg_mode=1
```

## Use Control Center on Steam deck (or bazitte OS)

By default, browser can't access the built-in controller. Run the following command : 
```
flatpak --user override --filesystem=/run/udev:ro <package>
```

`<package>` being the browsers package (e.g. `org.chromium.Chromium`, `com.microsoft.Edge` or `org.mozilla.firefox` )

Open the Control Center in your browser, enjoy 🚀 ! 