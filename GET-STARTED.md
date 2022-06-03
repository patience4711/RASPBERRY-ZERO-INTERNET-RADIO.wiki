## connect to wifi
When you power the RPI for the 1st time, it can't connect to your wifi network. After all it does not know what wifi network and the wifi password. It now opens its own network, the so called accesspoint. You connect to that and tell the RPI the network data. After a reboot it is connected. Thats all, you have a full operational radio.<br><br>
## settings
You should now expand the filesystem to use your whole sdcard. Go to **** menu -> system -> expand fs **** and follow the instructions. 

## stations
You can easy configure 2 stationslists. Go to **** menu -> stations -> list 1 ****  
Here you can delete and add stations. A station entry consists of 2 lines, each terminated with a hash (#).
The first line is the name of the station, you can make that up yourself. The second line is the url. E.g.<br>
RADIO10_60en70-er_jrs#<br>
playerservices.streamtheworld.com/api/livestream-redirect/TLPSTR18.mp3#<br>


