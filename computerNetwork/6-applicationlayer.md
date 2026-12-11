# **APPLICATION LAYER**


## DNS (Domain Name System)
   > Built on top of udp - default port 53 . Resolves domain names to IP addresses.

   * also helps in load balancing as single domain name can be mapped to multiple IP addresses 

   * STRUCTURE OF DNS
       - top level domain (TLD) - .com, .org, .net, .edu, .gov, .mil, .int
       - domain name - example.com, example.org, example.net
       - subdomain - www.example.com, mail.example.com

    * WORKING OF DNS
         - When a user types a domain name into their browser, the DNS resolver sends a query to the DNS server.
         - The DNS server looks up the domain name in its database and returns the corresponding IP address.
         - The browser then uses this IP address to connect to the web server.

    * DNS PACKET ANATOMY
        - ip header - source and destination ip address
        - udp header - source and destination port number , length and checksum
        - dns header - transaction id, flags, question count, answer count, authority count, additional count 

![alt text](assets/image-16.png)


    - DNS PAYLOAD
              * questions - contains the actual query . each question has a name, type, and class field. 
              * answers - contains the resource records answering the questions
              * authority - contains resource records pointing to authoritative name servers for the domain
              * additional - contains resource records providing additional information related to the query
       

    - DNS RECORDS
            * A (Address) record - maps a domain name to an IPv4 address.
            * AAAA (IPv6 Address) record - maps a domain name to an IPv6 address.
            * CNAME (Canonical Name) record - maps an alias domain name to the canonical domain name.
            * MX (Mail Exchange) record - specifies the mail server responsible for receiving email for a domain.
            * TXT (Text) record - contains arbitrary text data associated with a domain, often used for verification and security purposes.
            * NS (Name Server) record - specifies the authoritative name servers for a domain.
            * PTR (Pointer) record - maps an IP address to a domain name, used for reverse DNS lookups.

    
