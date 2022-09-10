# Open Systems Interconnection (OSI) layers  
### Media Layers
1. Physical 
* Network interface card
* Medium - electric (copper), optic (fiber), WiFi (radio frequency - RF)
2. Data Link
* Frames are introduced in this layer. (uses layer1 for transmission)
https://en.wikipedia.org/wiki/Ethernet_frame
* Frames contain source / destination **MAC** address, payload. (Layer1 does not have MAC address)
* CSMA/CD (Carrier Sense Multiple Access with Collision Detection) helps hosts to decide when to send packets on a network avoids collision
* Switch is a Layer2 device that can be used to connect multiple layer2 devices. It maintains a MAC Address Table 
3. Network - responsible for packet forwarding, including routing through different routers 
### Host Layers  
4.  Transport - Eg: TCP (Transmission Control Protocol). TCP and UDP (User Datagram Protocol) port numbers work at Layer 4, while IP addresses work at Layer 3, the Network Layer
5. Session - creates session for 2 layers to communicate
6. Presentation - Eg: Encryption and Decryption of data for secure transmission. This layer “presents” data for the application or the network
7. Application - closest to the end user. Eg: Browsers and other user applications that connect to the internet

_Mnemonic_: **P**lease **D**o **N**ot **T**hrow **S**weet **P**ie **A**way  

![](https://github.com/kirandhamodharan/studynotes/blob/master/aws/osi_7layers.png?s=100)


