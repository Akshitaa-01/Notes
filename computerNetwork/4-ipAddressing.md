# NETWORK LAYER AND IP ADDRESSING

## **IP ADDRESSING** - IP addressing assigns logical addresses to network interfaces so packets can be delivered across networks.

    -> an IP address has a network prefix and a host/interface portion, as determined by its prefix length

    * network position - identifies the network to which the device belongs

    * host position - identifies the device on that network

    ->IPv4 is a 32-bit address, usually written as four decimal numbers separated by dots

    ->IPv6 is a 128-bit address, usually written as groups of hexadecimal digits separated by colons

    -> Public addresses are globally routable; private addresses are used within private networks and are not routed on the public Internet

    ->loopback address - local host address used for testing and troubleshooting

    ->Dynamic IP address - assigned automatically by a DHCP server and can change over time (usually used for home networks)

    ->Static IP address - configured to remain fixed, either manually or through a DHCP reservation

## SUBNETTING - Dividing an IP network into smaller networks by using different prefix lengths.

    ->A subnet mask or prefix length identifies the network portion of an IPv4 address; the network address identifies the subnet.

    ->two types of subnetting - classful and classless

   * **Classful** - divides IP address into fixed classes (A, B, C, D, E) based on the first few bits of the address. Each class has a predefined range of addresses and a default subnet mask.

         Class A - addresses from 1.0.0.0 to 126.255.255.255

            -> default subnet mask - 255.0.0.0(possible to have 16 million hosts on a single network) - network address is 1st octet and host address is 2nd,3rd,4th octet 

         Class B - addresses from 128.0.0.0 to 191.255.255.255

            -> default subnet mask - 255.255.0.0(possible to have 65,000 hosts on a single network) - network address is 1st and 2nd octet and host address is 3rd and 4th octet

         Class C - addresses from 192.0.0.0 to 223.255.255.255

            -> default subnet mask - 255.255.255.0(possible to have 254 hosts on a single network) - network address is 1st,2nd and 3rd octet and host address is 4th octet
        

    * **Classless** (CLASSLESS INTER-DOMAIN ROUTING) - allows for more flexible allocation of IP addresses by using variable-length subnet masks (VLSM). This means that subnets can be created with different sizes, allowing for more efficient use of IP address space.
     

    ->PREFIX LENGTH - number of leading bits used for the network portion. In CIDR notation, /24 means 24 network bits and 8 remaining bits in an IPv4 address.
    /1 - 128 ,
    /2 - 192 ,
    /3 - 224 ,
    /4 - 240 ,
    /5 - 248 ,
    /6 - 252 ,
    /7 - 254 ,
    /8- 255 ,
    /12 = /8 + /4 = 255.240.0.0


## **IP PACKET ANATOMY**

it contains the following fields -

    1. Version - indicates the version of IP being used (IPv4 or IPv6)
    2. Header Length - specifies the length of the IP header in 32-bit words
    3. Differentiated Services (DS) - carries traffic-class and congestion-notification information
    4. Total Length - specifies the total length of the IP packet, including header and data
    5. Identification - a unique identifier for the packet, used for fragmentation and reassembly
    6. Flags - control flags that indicate whether the packet can be fragmented or not
    7. Fragment Offset - specifies the position of a fragment in relation to the original packet
    8. Time to Live (TTL) - specifies the maximum time that a packet can exist in the network before being discarded
    9. Protocol - indicates the protocol used in the data portion of the packet (e.g., TCP, UDP)
    10. Header Checksum - a checksum value used to verify the integrity of the IP header
    11. Source Address - the IP address of the sender
    12. Destination Address - the IP address of the intended recipient
    13. ECN - the Explicit Congestion Notification bits, carried in the DS field, can signal congestion without dropping the packet

  ![alt text](assets/image-1.png)
  ![alt text](assets/image-2.png)


## **NAT** (Network Address Translation)  

Translates IP addresses (and often transport ports) as packets pass between networks. Home routers commonly let multiple private hosts share one public IPv4 address using PAT.

TYPES OF NAT

    1. Static NAT - a fixed one-to-one mapping between a private address and a public address.
    2. Dynamic NAT - temporarily maps private addresses to public addresses from a configured pool.
    3. PAT (Port Address Translation) - maps multiple private connections to one public address by using different transport port numbers; common in home routers.

USE 
1. multiple devices can share aa single public ip address
2. port forwarding - used to allow external devices to access services on the internal server
3. load balancing - used by distributing the incoming requests to multiple server, it is done by mapping a single public ip address to multiple internal ip addresses.

### **ROUTING SCENARIO**

1. 
![alt text](assets/image-3.png) 
* ARP REQUEST -> Host A broadcasts a request asking which device has B's local IPv4 address.
* ARP REPLY -> B replies with its MAC address. The switch learns the source MAC address and the port it arrived on.
* FRAME TRANSMISSION -> A sends the packet inside a frame addressed to B's MAC address, and the switch forwards it to B's port.

2. 
![alt text](assets/image-4.png)
* DETERMING THE GATEWAY 
* ARP REQUEST FOR GATEWAY -> A broadcasts an ARP request for the router's local interface address. The router replies with its MAC address.
* FRAME TRANSMISSION TO GATEWAY -> A sends pakcet encapsulated in a frame addressed to router mac address.
* ROUTER PROCESSING -> router recieves the fram checks its destination ip and forwards to appropriate network . router sends arp req to find c mac address , c responds and router forwards the pakcet 

3. 
![alt text](assets/image-5.png)
* DETERMING THE GATEWAY -> host m wants to send req to host s and m determines the its not in its local subnet 
* ARP REQUEST FOR GATEWAY -> A sends a req for mac address of router . router R responds with its mac address.
* FRAME TRANSMISSION TO GATEWAY -> A sends pakcet encapsulated in a frame addressed to router mac address.
* ROUTER PROCESSING AND NAT ->  router recieves the fram checks its destination ip , router changes the source ip to its public ip using NAT . router forwards the pcket to the internwt 
* INTERNET ROUTING -> packet is routed through various routers and switches in internet to reach host m 


## **ICMP** (INTERNET CONTROL MESSAGE PROTOCOL)

ICMP is carried within IP and reports network conditions, errors, and diagnostic information.
* its crucial for troubleshooting network problems 
* sends multiple request according to the situation 

* ICMP MESSAGES

1. Echo request and reply, used by ping to check whether a host responds
2. Reports that a destination or service is unreachable
3. Reports that a packet is too large to forward
4. Reports that a packet's TTL has expired
5. Can redirect a host to a better next hop


* ICMP LIMITATIONS

    ->>some firewalls block icmp msgs for security reasons , such as preventing ping floods or other type of attacks 

    ->>blockingg the msgs can also cause issues like tcp blackhole where th connection is established but data cannot send due to blocking 

    ->>icmp msgs themselves dont garuntee delivery 

    * PING UTILITY -> Ping uses icmp to diagnose network issues 
    * TRACE ROUTE UTILITY -> send packet with gradually increasing ttl values . each router along the path decrements the ttl . when ttl reaches zero , the router sends back an icmp time exceeded msg 

