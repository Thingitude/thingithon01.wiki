# Thingithon links etc.
## Thingithon application details on TTN
I have registered an application on TTN called Thingithon.  Its APPEUI is **70B3D57ED0000327**  and the ACCESS KEY is **mtfHdaqXFSLv0Vu2QuW38vy3XxYfuXwTaWcOWSpcaYA=**  which you'll need to authenticate with Mosquitto.  
To subscribe to the messages on Mosquitto follow [this guide](https://staging.thethingsnetwork.org/wiki/Backend/Connect/Application#connect-an-application_streaming-data_mqtt-broker) or [this one](https://staging.thethingsnetwork.org/applications/70B3D57ED0000327/getting-data) which offers some node.js code in addition to the mosquitto topic. 
 
Currently there are no devices registered.  They can be registered [here](https://staging.thethingsnetwork.org/applications/70B3D57ED0000327)  

## TTN workshop application details on TTN
We have a separate application on TTN for our workshops.  Its APPEUI is **70B3D57ED000010A** and the ACCESS KEY is **S5i//oLLLv/TMcW8iODdWVv4oKIG/KAL/Y56u4l0soo=** if you are interested in using it.  

There are two devices currently associated with this application:  
* ThingInnovations Arduino Shield - which authenticates using a personalised Device ID of 0000000002011E08 - you can see its data appearing on our [workshop app](http://thingitude.com/ttn/mysensor.php?node=0000000002011E08)  
* TTN UNO - which uses Over The Air Authentication (OTAA) and has a device ID of 0004A30B001B67C9 - you can see its (fake) data appearing on our [workshop app](http://thingitude.com/ttn/mysensor.php?node=0004A30B001B67C9)  

On Mosquittio you can see both devices' data by subscribing to "70B3D57ED000010A/devices/+/up"  on staging.thethingsnetwork.org  

## Links  
### Reading Hotspot
[Reading Hotspot wiki](https://github.com/Thingitude/project-wiki/wiki/Reading-Hotspot-project) - explains a bit about what the project is and how the devices work  
[Reading Hotspot code](https://github.com/Thingitude/Hotspot) - repository for the Reading Hotspot project  
[Thingithon hotspot code](https://github.com/Thingitude/thingithon01) - PLEASE USE THIS AREA

### The Things Network
[TTN UNO Tutorial](https://github.com/TheThingsNetwork/examples/tree/master/workshops/TheThingsUno) - good practical step by step for connecting a TTN UNO to The Things Network  
[ThingInnovations Arduino Shield Workshop](http://thinginnovations.uk/workshop.pdf) the workshops we have run all used this  
[The Things Network back end](https://staging.thethingsnetwork.org/wiki/Backend/Overview) - explains how the back end works  
[LoraWAN overview](https://staging.thethingsnetwork.org/wiki/LoRaWAN/Overview)  
[TTN Forum](http://forum.thethingsnetwork.org/) - great for support on The Things Network

### Local TTN sites
[Thingitude](http://thingitude.com) - promoting community driven IoT projects  
[TTN Reading](http://ttnreading.org) - our website/wiki (may be replaced with Thingitude)  
[Facebook](https://facebook.com/ttnreading)  
[Google+](https://plus.google.com/u/0/communities/115403207135763255186)




