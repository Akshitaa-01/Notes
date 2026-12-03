# NETWORK DEVICES

* **NIC** (Network Interface Card) - A hardware component that connects a device to a network.
    
    ->usually has a MAC (Media Access Control) address, commonly written as 12 hexadecimal digits, used for local-link delivery
     
    ->operates in both layer 1 and layer 2 of osi model

* **HUB** - A layer 1 device that connects computers on a local network and repeats incoming signals to all its ports.

    ->operates in layer 1 of osi model

    ->broadcasts data to all devices connected to it

* **BRIDGE** - A layer 2 device that connects network segments and forwards frames based on MAC addresses.

    ->operates in layer 2 of osi model
* **SWITCH** - A device that connects multiple devices in a network and allows them to communicate with each other.

    ->operates in layer 2 of osi model

    ->forwards frames to the correct port using a MAC address table, reducing unnecessary traffic

* **ROUTER** - A device that connects networks and forwards packets between them using IP addresses and routing information.
   
    ->reads the destination ip address and forwards the data to the next hop 
* **MODEM** (modulator-demodulator) - A device that converts data into signals suitable for a communication line and converts received signals back into data.

    ->modem and router are combined together in modern devices provided by isp

* **GATEWAY** - A device or service that connects networks; it can translate between different protocols.

    ->a default gateway is the local router address that a host uses to reach destinations outside its subnet

* **ISP** (Internet Service Provider) - A company that provides Internet access to individuals and organizations.

    ->have different tiers 

* **FIREWALL** - A security device that monitors and controls incoming and outgoing network traffic based on predetermined security rules.

    ->can be inside or outside the network

    ->types - hardware firewall(filter tarffic b/w networks) and software firewall(filter traffic entering and leaving the device)

* IP addresses identify network interfaces for routing between networks; transport-layer port numbers identify application endpoints on a host.


IP addresses are used for routing between networks, while MAC addresses deliver frames across a local link.
