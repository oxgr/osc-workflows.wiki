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

### Setup Node-RED
Follow instructions [here](https://nodered.org/docs/getting-started/raspberrypi). You would ideally run Node-RED **as a service** or have it **autostart on boot**.

To edit the network, open a browser on the Pi or another device connected to the same network and navigate to `http://<ip>:1880`, where `<ip>` is the Pi's IP address i.e. `http://192.168.0.10:1880`

### Install packages

#### OSC
An external OSC node needs to be installed to be able to encode/decode OSC messages.

Open the sidebar and click on *Manage palette*.

<img width="327" alt="1-1-sidebar" src="https://github.com/oxgr/osc-workflows/assets/75142042/3cf86ebd-dfa4-471e-853c-177f14b26a10">

Click on *Install* and search for `osc`. Install the package called `node-red-contrib-osc`.

<img width="723" alt="1-2-install" src="https://github.com/oxgr/osc-workflows/assets/75142042/569eff6d-740a-45ec-849b-d7912c0fe190">

### Send 
Set up a network with *GPIO in*, *range*, *osc*, and *udp out*. The *range* is optional, but standardising value ranges makes it easier for the receiving end.

<img width="699" alt="2-overview" src="https://github.com/oxgr/osc-workflows/assets/75142042/674495c3-a1d7-4dd3-8f7d-af5c558c75d4">

- *GPIO in* - set the relevant pin.
<img width="773" alt="3-gpio" src="https://github.com/oxgr/osc-workflows/assets/75142042/33959e46-a3b4-4e77-b619-369c9fc13f4f">

- *range* - set the input range to incoming values and output range to 0-1. 
<img width="723" alt="4-range" src="https://github.com/oxgr/osc-workflows/assets/75142042/de2b202b-772f-474e-9442-3ff0efc99c7c">

- *osc* - set the path to the OSC message.
<img width="667" alt="5-osc" src="https://github.com/oxgr/osc-workflows/assets/75142042/3de1cd1f-ff31-49f5-8e15-fccd53976a04">

- *udp out* - set the port and IP address of the receving device.
<img width="633" alt="6-udp" src="https://github.com/oxgr/osc-workflows/assets/75142042/e758dc7c-3c65-4dc9-941c-1814c89e6ad7">

To monitor the values coming at any point, add a *debug* node and see the values coming in by clicking on the bug icon on the top-right.

Now you should be good to go!