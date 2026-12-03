# Models 
> They were introduced so data could move from one place to another. We have layered models for every layer there are set of rules and protocols to follow .

## OSI MODEL (open systems interconnection)
> conceptual framework which helps standardize and describe fucntion of communication network 
- Its  helps to improve each layer seperately 
- Physical hardware doesnt affect layers 
### LAYERS 
1. Application layer 
-> human computer interaction layer 
2. Presentation layer 
->ensures the data is in usual format including encrpt, decrpt, machine code translation 
3. Session layer ->maintains connection using port and sessions, does auth and authorization 
4. Transprort layer -> transmits data end to end using tcp and udp, data is segmented and each one has destination and source port and sequence numer 
5. Network layer -> decides which route to take , does logical addressing (ip addressing)
6. Data link layer -> defines the foormat of data on network includes framing which includes source mac address(12 digit) and destination mac address
7. Physicaal layer -> transmits raw bit stream over physical medium 

> RAW-->ENCRPT-->SEGMENT-->PACKET-->FRAME-->BITS

## TCP/IP MODEL (transmission control protol/internet protocol)
- developed by arpa
> Set of communication protocols 
### LAYERS 
1. Application layer -> protocols for communication b/w app process
2. Transprort layer -> end to end communication b/w applicaton process using port numbers 
3. Network layer -> end to end communication b/w host using ip addresses.
4. Data link layer ->  hop to hop delivery using local network using mac addrwss and  switches
5. Physical layer -> send bits over physical medium 
![alt text](assets/image.png)


## MESSAGE DELIVERY 
Four ways -
1. UNICAST - one2one like netflix stream 
2. BROADCAST- one2all 
3. MULTICAST- one2grounp
4. ANYCAST- one2nearest. Anycast routes traffic to one of several servers sharing an IP address, generally based on routing distance.

