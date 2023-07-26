There are numerous ways to work with OSC on a Pi. If interested in a more visual programming method, try out [Node-RED](#Node-RED). If you prefer a traditional text-based method, consider Python or Javascript.

## Node-RED
[Node-RED](https://nodered.org/) is a visual programming framework based on Node.js that lets you do a lot of what you can do in code, but with a friendlier node/network-based interface and a browser-based editor.

- Pros
	- simple setup
	- built-in messaging protocols
	- easy to deal with GPIO data
	- editable from other devices in network
- Cons
	- not very maintained
	- a bit of a learning curve

### Setup
Follow instructions [here](https://nodered.org/docs/getting-started/raspberrypi). You would ideally run Node-RED **as a service** or have it **autostart on boot**.

To edit the network, open a browser on the Pi or another device connected to the same network and navigate to `http://<ip>:1880`, where `<ip>` is the Pi's IP address i.e. `http://192.168.0.10:1880`

### Send 
Set up a network with *GPIO in*, *range*, *osc*, and *udp out*. The *range* is optional, but standarding value ranges makes it easier for the receiving end.


```mermaid
graph LR;
	gpio(GPIO in)
	range(range)
	osc(osc)
	udp(udp out)
	gpio-->range-->osc-->udp
```

- *GPIO in* - set the relevant pin.
- *range* - set the input range to incoming values and output range to 0-1. 
- *osc* - set the path to the OSC message.
- *udp out* - set the port and IP address of the receving device.