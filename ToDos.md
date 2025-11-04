## Software

- [x] migrate to latest yarn (or pnpm?)
- [x] handle 4G hat & init SMS.
- [x] check if custom i2c-bus package is really needed ? => it is!
- [x] create a service to handle SSH tunel start/stop
- [x] Add TUI action to configure SMS sender & SSH settings in rover conf 
- [x] Deploy control app to mestres.fr sub domain
- [x] Add a command to disable/enable Wifi interface
- [x] Add Voltage/Current sensor to monitor battery
- [ ] get rid of `pi-camera-connect` as it uses legacy camera & prevent from using recent camera ([IMX219-160IR](https://github.com/romgere/MyExoMy/wiki/Misc#imx219-160ir-camera)) (maybe https://github.com/MatAtBread/pi-camera-native ?)

- [ ] Allow ssh connexion through tunnel ?
- [ ] Document available SMS command on Wiki
- [ ] Improve camera settings
  - Allow read current settings then show as default in UI
  - Allow make changes persistent
- [ ] Add "inserse axe" (gyro, compas) settings & proximity sensor "map" + config script
- [ ] Add sound alertes in UI ?
- [ ] Hard/Soft Iron calibration script (https://gist.github.com/srlm-io/fafee8feed8bd5661266#file-hardironcalibration-ino)
- [ ] Make some service more resiliant (allow sensor service to work if one or more sensors are not detected/not working) 
- [ ] Store GPS trace (& add some command to start/stop the recording)
- [ ] Secure rover connection (OTP code via SMS ?)
- [ ] Refactor asset loading (leaflet & shoelace)
- [ ] Update Ember app to latest Ember version (& use vite ?)

## Hardware

- [ ] Convert mast to a 2D moving camera holder

## Various

- [x] Add some picture/screenshots of rover, UI & TUI in readme
- [x] ~~plug arduino to raspberry with I2C &~~ send LiPO battery voltage ?
- [ ] Export some list & link to used component (battery, 4g hat, sensor) & ensure other can build the rover
