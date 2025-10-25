## Software

- [x] migrate to latest yarn (or pnpm?)
- [x] handle 4G hat & init SMS.
- [x] check if custom i2c-bus package is really needed ? => it is!
- [x] create a service to handle SSH tunel start/stop
- [ ] Deploy control app to mestres.fr sub domain
- [ ] Add TUI action to configure SMS sender in rover conf (& other "string" like value, need first to find a way to rener a text input in TUI)
- [ ] Add a command to disable/enable Wifi interface
- [ ] Allow ssh connexion through tunnel ?
- [ ] Improve camera settings
  - Allow read current settings then show as default in UI
  - Allow make changes persistent
- [ ] Add "inserse axe" (gyro, compas) settings & proximity sensor "map"
- [ ] Add sound alertes in UI ?
- [ ] Hard/Soft Iron calibration script (https://gist.github.com/srlm-io/fafee8feed8bd5661266#file-hardironcalibration-ino)
- [ ] Make some service more resiliant (allow sensor service to work if one or more sensors are not detected/not working) 
- [ ] Improve logger 
  - Write log to file
  - Add some color ?
  - make critical logs available in UI
- [ ] Store GPS trace (& add some command to start/stop the recording)
- [ ] Secure rover connection (OTP code via SMS ?)
- [ ] Refactor asset loading (leaflet & shoelace)
- [ ] Update Ember app to latest Ember version (& use vite ?)

## Hardware

- [ ] Convert mast to a 2D moving camera holder

## Various

- [ ] Add some picture/screenshots of rover, UI & TUI in readme
- [ ] Export some list & link to used component (battery, 4g hat, sensor) & ensure other can build the rover
- [ ] plug arduino to raspberry with I2C & start with sending LiPO battery voltage ?