# Models
> Network models organize communication into layers. Each layer has specific responsibilities and interacts with the layers above and below it.


## ENCAPSULATION
> Encapsulation is the process in which each network layer takes the data from the layer above as its payload, adds its own control information (usually a header, and sometimes a trailer), and passes it to the next lower layer. This allows each layer to provide additional functionality independently.
## OSI MODEL (open systems interconnection)
> A seven-layer reference model used to describe and standardize network communication.
- It helps explain and troubleshoot network functions layer by layer.
- Changes at one layer can often be made without changing the others, when their interfaces remain compatible.
### LAYERS 
1. Application layer 
-> Provides network services to user-facing applications.
2. Presentation layer 
-> Formats, encodes, or encrypts data so the receiving system can interpret it.
3. Session layer -> Establishes, manages, and ends communication sessions between applications.
4. Transport layer -> Provides end-to-end delivery between applications; TCP and UDP use port numbers to identify applications.
5. Network layer -> Uses logical addresses such as IP addresses and routes packets between networks.
6. Data link layer -> Transfers frames across a local link; Ethernet frames commonly include source and destination MAC addresses (48 bits each).
7. Physical layer -> Transmits bits over a physical medium.

> RAW-->ENCRPT-->SEGMENT-->PACKET-->FRAME-->BITS

## TCP/IP MODEL (transmission control protol/internet protocol)
- developed by arpa
> A suite of protocols that defines how data is communicated across interconnected networks.
### LAYERS 
1. Application layer -> Protocols used by applications to exchange data.
2. Transport layer -> End-to-end communication between applications, using port numbers.
3. Network layer -> Addressing and routing packets between hosts using IP.
4. Data link layer -> Delivery of frames across a local link, often using MAC addresses.
5. Physical layer -> Sends bits over a physical medium.

![alt text](assets/image.png)


## MESSAGE DELIVERY 
Four ways -
1. UNICAST - one2one like netflix stream 
2. BROADCAST- one2all 
3. MULTICAST- one2grounp
4. ANYCAST- one2nearest. Anycast routes traffic to one of several servers sharing an IP address, generally based on routing distance.

