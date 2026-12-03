# **TRANSPORT LAYER**

* **PORT NUMBER**

    - Special codes that help devices know which specific application or service to send data to . It is a 16 bit number hence 2^16=65,535 possible numbers
    
    - commonly used ports
        1. 20 and 21 : file transfer protocol (FTP) for tranfering files b/w client and server
        2. 22 : Secure shell (SSH) tunneling protocol that create secure network connections 
        3. 25 : simple mail transfer protoccol (SMTP) used for email
        4. 53 : domain name system (DNS) 
        5. 80 : http 
        6. 123 : network time protocol (NTP) allows computer clocks to sync with each other , essential for encyption 
        7. 443 : https 
        8. 500 : Internet security association and key managemnet protocol (ISAKMP)
        9. 587 : Modern secure smtp that uses encrption

    - 0-1023 post number are reserved
    - 1024-4915 are also reserved for some apllications 

## **UDP (user datagram protocol)**
> fundamental protocol that operates at layer 4 of osi model on top of ip layer 
* STATELESS PROTOCOL  - meaning it doesnt maintain a connection between sender and reciever, each packet(datagram) is send independently 
* NO PRIOR COMMINCATION REQUIRED - Allows faster transmission compared to tcp
* SIMPLE AND MINIMAL HEADER- (8 BYTES)

* ADDRESSING WITH PORTS - each app on host can be uniquelly identified by its port number, facilitating communication b/w multiple apps 

      - Multiplexing- multiple data streams from different app are combined into one stream to send over a network
      - Deultiplexing - combined stream is then split back into original data streams at recieving end , directing the data into appropriate app based on ports
    ![alt text](assets/image-6.png)

* USE CASES OF UDP
    - video streaming 
    - VPN (virtual private network)
    - DNS
    - webRTC
    
* EXAMPLE OF UDP COMMUNICATION 

![alt text](assets/image-7.png)

* UDP DATAGRAM ANATOMY 
    1. source port and destination port 
    2. length(16 bits)- specifies total length of udp datagram 
    3. checksum(16 bits)-uses for err checking of header and data 
    4. datasection 

* UDP PROS 
    1. Simple 
    2. low latency 
    3. no congestion control 
    4. low overhead as header size small 
    4. stateless 

* UDP CONS
    1. no awknowlegment and no gaurantee of delivery 
    2. security issues because no auth is there making it susceptible to attacks . hence it is uses in DoS attacks (denial of service) because server must process each incoming packet 
    3. no flow control 
    4. no congestion control


## **TCP (transmission control protocol)**
- RELIABLE - ensures data is delivered accurately in correct order. uses checksum for err detection and mechanism for retransmission 
- CONNECTION ORIENTED - maintains the state of connection , allowing for consitent and reliable communictaion 
- POST BASED COMMUNICATION - uses ports to identify different apps on same host , enabling concurrent conections 

- connection is identified by 4 properties ( sourceip , sourceport, destinationip , destinationport )

### 3-way handshake 
 
![alt text](assets/image-8.png)

* SEQUENCE NUMBER - given to keep the track of order of segments 


### ERROR HANDLING 
    > if a segment is lost , the reciever will not acknowledge it , prompting the sender to retransmit the data 

* **TIMEOUTS**
    > if awknowledgemnet is not recived within certain time frame , the sender retransmits


### CONNECTION TERMINATION (FOUR WAY HANDSHAKE)
![alt text](assets/image-9.png)


* USE CASES 
    1. chat application 
    2. remote shells and db connections 
    3. web commication - http 1 and 2 rely on tcp for reliale ddata transfer 3 uses QUIC whcih is build on UDP 
    4. used for bidirectional communication 

* TCP SEGMENT ANATOMY 
    > It is encapsulated within an ip packet as its payload . segment contains header followed by data 

    - size of header can be 20-60 byte 
    - ![alt text](assets/image-10.png)  ![alt text](assets/image-11.png) ![alt text](assets/image-12.png)
    
* MAXIMUM SEGMENT SIZE (MSS)
    > used in optimizing network performance and avoiding fragmentation. 
    - CALCULATION OF MSS
           * based on MTU (maximum transmission unit) - larrrgest size of packet that can be send over the network 

           * for ethernet MTU is 1500 bytes 

           * for calculation , the size of ip header(20 bytes) and tcp header(20 bytes) is subtracted from MTU to get MSS

           * MSS = MTU - (IP header + TCP header) = 1500 - (20 + 20) = 1460 bytes for each segment 

* TCP CONNECTION STATES

    1. ESTABLISHED - connection is open and data can be sent and received
    2. FIN_WAIT_1 - happens when one side(CLIENT) of connection wants to close the connection and sends FIN segment to other side(SERVER)
    3. CLOSE_WAIT - happens when one side(SERVER) recieves fin , it sends an ack back and enters close wait state , waiting for application to close the connection
    4. FIN_WAIT_2 - happens when the side(CLIENT) that sent fin recieves ack from other side and enters fin wait 2 state , waiting for other side(SERVER) to send fin
    5. LAST_ACK - happens the server sends fin to client and waits for ack from client before closing the connection
    6. TIME_WAIT - when client reciever fin from server and sends ack back , it enters time wait state to ensure that the ack is recived by server before closing the connection,usually for 2*MSL (maximum segment lifetime) to ensure that any delayed packets are discarded before the connection is fully closed
    7. CLOSED - connection is fully closed and resources are released

    ![alt text](assets/image-13.png)

* TCP FLOW CONTROL
    > ensuresthat sendder does not overwhelm the reciever with more data than it can handle. Its distinct from congestion control, whch deals with managing data transmision accross network to avoid congestion and packet loss. 

    * Reciever capacity - how much data the reciever can handle at a time ,  can vary based on proccessing power and memory availability.

    * TCP segment - sender needs to manage how many segments it can send before waiting for awk from reciever 

    * Receiver buffer - reciver has a buffer where the incoming data is stored before being processed. 

    * Receiver window - determines the amt of data that can be send before waiting for awk . its dynamic valur that changes bases of current state of reciver buffer 

    * Sliding window protocol -  allows the sender to send multiple packes before waiting for awk , its should be withing the limit of receiver window size. 

    * to accomodate larger data transfer , tcp includes windoww scaling option that allows for larger window sizes , scaling factor-> 0-14 , can go upto 1GB .This is negoctiated at the start of the connection during the 3-way handshake.

* TCP CONGESTION CONTROL
    > how much the network can handle and how fast data can be transmitted through a network, it involves considering capaicity of middleboxes(like routers and switches) and the overall network conditions.(sending too much data too quickly can lead to router droping packets and causing congestion collapse)
    * CONGESTION WINDOW - its a property of sender . It has two main congestion control algorithms : 
         - TCP SLOW START 

               * We begin with a small congestion window size (usually 1 or 2 segments) and increase it exponentially with each ack received until we reach a threshold (ssthresh). Once we reach ssthresh, we switch to linear growth (congestion avoidance phase) .

            ![alt text](assets/image-14.png)

        - TCP CONGESTION AVOIDANCE

               * Once we reach the ssthresh, we switch to a linear growth phase. In this phase, we increase the congestion window size by 1 segment for each round-trip time (RTT) until we detect packet loss. This helps to avoid overwhelming the network and causing congestion.
    
    * CONGESTION NOTIFICATION - TCP uses packet loss as a signal of congestion. ECN (Explicit Congestion Notification) is an extension to TCP that allows routers to mark packets instead of dropping them when they experience congestion. This way, the sender can reduce its sending rate without waiting for packet loss to occur.

    * CONGESTION DETECTION - detected through packet loss . ACTIONS TAKEN:
          - reduce ssthresh and set it to half of curret flight size(no. of unawk packets)
          - reset cwnd to 1 segment and enter slow start phase again.

         ![alt text](assets/image-15.png)

    * TCP PROS
        1. gauranteed delivery of data
        2. connection is established before data transfer begins
        3. flow control and congestion control mechanisms to ensure efficient data transfer
        4. ordered packet delivery 
        5. security 
    * TCP CONS

        1. larger header size (20-60 bytes) compared to UDP (8 bytes)
        2. latency due to connection establishment and error handling mechanisms
        3. stateful protocol requires more resources to maintain connection state
        4. head of line blocking - if a packet is lost , all subsequent packets must wait for retransmission of lost packet before they can be processed , leading to delays in data delivery
        5. complex - managing connection states, flow control, and congestion control adds complexity to the protocol implementation

    * ADDRESSING TCP LIMITATIONS 
        1. head of line blocking - in protocols like QUIC , this problem is addressed by alowing multiple streams within a single connection, each stream independently retransmiting lost packets without blocking other streams. This allows for more efficient data transfer and reduces latency in case of packet loss.
        2. single connection limitation - using tcp for multiple connections can lead to inefficiencies , if one packed lost , all streams r delayed . CONNECTION POOLING is a technique used to manage multiple connections efficiently. 