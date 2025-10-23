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