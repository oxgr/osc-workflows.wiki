### OSC
At its core, OSC is simply a protocol that determines how devices package, send, and receive data. 

- Messages are sent to devices using their IP address.
- Messages are further divided into OSC addresses. 
- Messages can be of different types (text, number) and the handling of types is usually determined by the implementation you choose for your device.

### IP address
A networking address that identifies devices in a local network. On Linux machines, this can usually be found by running `hostname -I` into a terminal. 

Example:
```
192.168.0.1
10.0.0.19
```
Numbers are separated by a period (`.`) and usually range from 0-255.

For simple networks, the **first three numbers determine the network** and is set by the router.

The **final number is unique** to each device connected to the network.