The following HomeSeer plugins have been tested with docker-homeseer:

### Working
As of 6/18/2018 these plugins have been tested as being able to be installed and configured with no major errors (i.e. they look like the are fully working, not every function of each plugin has been tested, please add issues to the notes column.

| Plugin|Plugin Version| HS version  |  Notes |
|---|---|---|---|
| AirplaySpeak|3.0.0.13 |3.0.0.435|Needs avahi-daemon installed and running.| 
|CasaTunes|3.0.0.9|3.0.0.435| 
|Chromecast|3.0.0.21|3.0.0.435|Needs avahi-daemon installed and running.|
|EnvisaLink|3.0.0.40|3.0.0.435||
|HSBuddy|3.9.610.5|3.0.0.435|Earlier versions do not work, fix was made by plugin author.|
|ImperiHome|3.0.0.28|3.0.0.435||
|ISYInsteon|3.0.1.6|3.0.0.435|Earlier versions do not work, fix was made by plugin author.|
|MeiHarmonyHub|3.0.3.12|3.0.0.435||
|NetCam|3.0.0.14|3.0.0.435||
|UltraECM3|3.0.6678.32.449|3.0.0.435||
|Z-wave|3.0.1.218|3.0.0.435||


### Not Working
| Plugin|Plugin Version| HS version  |  Notes |
|---|---|---|---|
|SurveillanceStation|1.0.2.0|3.0.0.435| plugin cannot read oe write to ini file, ini file present from plugin installation, container and host permissions do not seem to be issue |
