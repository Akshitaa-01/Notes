# NETWORK LAYER AND IP ADDRESSING

## **IP ADDRESSING** - A numerical label assigned to each device connected to a computer network .

    -> it has two parts 

    * network position - identifies the network to which the device belongs

    * host position - identifies the device on that network

    ->IPv4 four numbers separated by dot

    ->IPv6 eight numbers separated by colon   

    -> 2 kinds of ip address - public( unique to every device - router has a ip address and our local devices talk to internet through this ) and private(local network assigned by router - only exist in LAN NOT VISIBLE OUTSIDE )

    ->loopback address - local host address used for testing and troubleshooting

    ->Dynamic IP address - assigned automatically by a DHCP server and can change over time (usually used for home networks)

    ->Static IP address - manually assigned(PERMANENTYLY RESERVED)and remains constant (used for servers and devices that require a fixed address)

## SUBNETTING - A technique used to divide a larger network into smaller subnetworks (subnets) to improve network performance and security.

    ->every subnet hhas two things-
    * subnet mask - determines whther any given IP address belongs to the same subnet or not
    * network address - identifies the subnet to which a device belongs

    ->two types of subnetting - classful and classless
    * **Classful** - divides IP address into fixed classes (A, B, C, D, E) based on the first few bits of the address. Each class has a predefined range of addresses and a default subnet mask.
        1. Class A - addresses from 1.0.0.0 to 126.255.255.255

            -> default subnet mask - 255.0.0.0(possible to have 16 million hosts on a single network) - network address is 1st octet and host address is 2nd,3rd,4th octet 
        2. Class B - addresses from 128.0.0.0 to 191.255.255.255

            -> default subnet mask - 255.255.0.0(possible to have 65,000 hosts on a single network) - network address is 1st and 2nd octet and host address is 3rd and 4th octet
        3. Class C - addresses from 192.0.0.0 to 223.255.255.255

            -> default subnet mask - 255.255.255.0(possible to have 254 hosts on a single network) - network address is 1st,2nd and 3rd octet and host address is 4th octet
    
    * **Classless** (CLASSLESS INTER-DOMAIN ROUTING) - allows for more flexible allocation of IP addresses by using variable-length subnet masks (VLSM). This means that subnets can be created with different sizes, allowing for more efficient use of IP address space.
     
    ->PREFIX LENGTH - number of bits used for the network portion of the address. It is represented as a number after a slash (/) in CIDR notation. For example, /24 means that the first 24 bits are used for the network portion, leaving 8 bits for the host portion. 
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
    3. Type of Service - indicates the priority and quality of service for the packet
    4. Total Length - specifies the total length of the IP packet, including header and data
    5. Identification - a unique identifier for the packet, used for fragmentation and reassembly
    6. Flags - control flags that indicate whether the packet can be fragmented or not
    7. Fragment Offset - specifies the position of a fragment in relation to the original packet
    8. Time to Live (TTL) - specifies the maximum time that a packet can exist in the network before being discarded
    9. Protocol - indicates the protocol used in the data portion of the packet (e.g., TCP, UDP)
    10. Header Checksum - a checksum value used to verify the integrity of the IP header
    11. Source Address - the IP address of the sender
    12. Destination Address - the IP address of the intended recipient
    13. Explicity Congestion Notification (ECN) - indicates whether the packet is experiencing congestion in the network

  ![alt text](assets/image-1.png)
  ![alt text](assets/image-2.png)


## **NAT** (Network Address Translation)  

Allows multiple devices on a private network to share a single public IP address when accessing the internet. 

TYPES OF NAT

    1. Static NAT - one to one mapping between a private IP address and a public IP address. it is used when a specific device on the private network needs to be accessible from the internet using a fixed public IP address.
    2. Dynamic NAT - many to many mapping where the router dynamically assigns a public IP address from a pool of available addresses to a private IP address when the device initiates a connection to the internet. 
    3. PAT (Port Address Translation) - also known as "NAT overload," allows multiple devices on a private network to share a single public IP address by using different port numbers for each connection. This is the most common form of NAT used in home networks.

USE 
1. multiple devices can share aa single public ip address
2. port forwarding - used to allow external devices to access services on the internal server
3. load balancing - used by distributing the incoming requests to multiple server, it is done by mapping a single public ip address to multiple internal ip addresses.

### **ROUTING SCENARIO**

1. 
![alt text](assets/image-3.png) 
* ARP REQUEST -> host A wants to send a packet and needs to know the mac address of B, so it send a ARP req :"who has ip address 192.186.1.2?" , this req is broadcasted to all devices in lan 
* ARP REPLY -> B responds with its mac address , switch recieves the reply and maps B ip and mac address tto its ports
* FRAME TRANSMISSION -> A knows B mac addres and it sends pakcet encapsulated in a frame addressed to b mac adress and switch forward frame directly to B 

2. 
![alt text](assets/image-4.png)
* DETERMING THE GATEWAY 
* ARP REQUEST FOR GATEWAY -> A sends a req for mac address of 192.168.1.0 . router R responds with its mac address.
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

IT OPERATES ON TOP OF IP AND IS USED TO SEND INFO MSG B/W NETWORK DEVICES 
* its crucial for troubleshooting network problems 
* sends multiple request according to the situation 

* ICMP MESSAGES

1. Echo req and reply used by ping utility to check reachability of host 
2. informs if destination or post is unreachable 
3. indicates if the packet is too large and fragmentation needed 
4. notifies when packets ttl has expired 
5. router telling a device to use a better route 


* ICMP LIMITATIONS

->>some firewalls block icmp msgs for security reasons , such as preventing ping floods or other type of attacks 

->>blockingg the msgs can also cause issues like tcp blackhole where th connection is established but data cannot send due to blocking 

->>icmp msgs themselves dont garuntee delivery 

* PING UTILITY -> Ping uses icmp to diagnose network issues 
* TRACE ROUTE UTILITY -> send packet with gradually increasing ttl values . each router along the path decrements the ttl . when ttl reaches zero , the router sends back an icmp time exceeded msg 

