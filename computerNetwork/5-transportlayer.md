# **TRANSPORT LAYER**

* **PORT NUMBER**

    - 16-bit numbers (0–65,535) used by transport protocols to identify application endpoints on a host.
    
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

    - 0–1023 are well-known ports; 1024–49151 are registered ports; 49152–65535 are dynamic/private ports.

## **UDP (user datagram protocol)**
> A transport-layer protocol that sends datagrams without establishing a connection.
* CONNECTIONLESS - UDP does not establish or maintain a connection; each datagram is handled independently.
* NO HANDSHAKE REQUIRED - avoids connection setup, which can reduce delay
* SIMPLE AND MINIMAL HEADER- (8 BYTES)

* ADDRESSING WITH PORTS - ports help deliver data to the correct application on a host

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
    3. Checksum (16 bits) - detects corruption in the UDP header and data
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
- RELIABLE, ORDERED BYTE STREAM - TCP uses acknowledgments and retransmission to provide ordered delivery while a connection is available; delivery is not guaranteed if the connection fails.
- CONNECTION ORIENTED - establishes a connection and maintains state between the endpoints.
- PORT BASED COMMUNICATION - uses ports to identify application endpoints on a host.

- connection is identified by 4 properties ( sourceip , sourceport, destinationip , destinationport )

### 3-way handshake 
 
![alt text](assets/image-8.png)

* SEQUENCE NUMBER - given to keep the track of order of segments 


### ERROR HANDLING 
    > TCP detects missing data through acknowledgments and timers, then retransmits as needed.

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
    
    * CONGESTION NOTIFICATION - Packet loss can signal congestion. With ECN support, network devices can mark packets instead of dropping them, allowing endpoints to respond to congestion.

    * CONGESTION DETECTION - detected through packet loss . ACTIONS TAKEN:
          - reduce ssthresh and set it to half of curret flight size(no. of unawk packets)
          - reset cwnd to 1 segment and enter slow start phase again.

         ![alt text](assets/image-15.png)

    * TCP PROS
        1. reliable, ordered delivery while the connection remains available
        2. connection is established before data transfer begins
        3. flow control and congestion control mechanisms to ensure efficient data transfer
        4. ordered delivery of bytes to the receiving application
        5. no encryption by default; security is usually provided by protocols such as TLS
    * TCP CONS

        1. larger header size (20-60 bytes) compared to UDP (8 bytes)
        2. latency due to connection establishment and error handling mechanisms
        3. stateful protocol requires more resources to maintain connection state
        4. head-of-line blocking - later bytes on the same TCP connection wait for missing bytes to be retransmitted
        5. complex - managing connection states, flow control, and congestion control adds complexity to the protocol implementation

    * ADDRESSING TCP LIMITATIONS 
        1. head of line blocking - in protocols like QUIC , this problem is addressed by alowing multiple streams within a single connection, each stream independently retransmiting lost packets without blocking other streams. This allows for more efficient data transfer and reduces latency in case of packet loss.
        2. Multiple TCP connections can add overhead; connection pooling reuses open connections to reduce setup costs.