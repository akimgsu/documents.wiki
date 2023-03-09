# Overview
A network is a collection of interconnected nodes or devices that are linked together to enable communication and the sharing of resources.

* category - size: LAN, WAN, PAN(Personal Area Network), MAN
* category - structure: Star, Mash, Bus, Tree, Ring, Hybrid
* Category - communication way: Unicast, Multicast, Broadcast

### Network Protocol
A network protocol is a set of rules and standards that govern the communication and exchange of data between devices on a network. 
* Ethernet protocol (MAC address) : communication with short distance
* ICMP, IPv4, ARP, (IP address) : communicating with long distance
* TCP, UDP (Port#) : communicating with programs

### Protocol OSI model

<img width="467" alt="Screen Shot 2022-11-30 at 2 02 08 PM" src="https://user-images.githubusercontent.com/46454047/204885762-627e51bd-4028-4543-9f0b-fda872659a1a.png">

# Network Model
* Protocol method: Encapsulation(High to Low), Decapsulation(Low to High)
* Structure: [header][payload][footer]
* OSI 7 Layers

## 2 Layer
### MAC address or NIC(Network Interface Card)
* 16 hexadecimal like AA:BB:CC:DD:EE:FF
* 3bites are company name others are unique# by the company

### Ethernet: 2 layer protocol
* 14 bites: [destination address][source address][2bytes, IPv4, ARP]

## 3 Layer
* IP address - IPv4

### Kind of IP addresses
|Name| Describes|
| -- | -- |
| Network ID | Smallest IP address in network band |
| Broadcast Address | Biggest IP address in network band |
| Gateway Address | Smallest IP address + 1 or biggest IP address - 1 in network band |

* History : Class IP address --> Classless --> Private and Public --> IPv6
* Special IP: Newwork ID, Broadcast address
* Private IP & Public IP: Hosts in the internal network are assigned private IP and communicate with the external network by changing to a public IP.
* Using NAT(Network Address Translation) table

### IPv4 Protocol
 
<img width="1017" alt="Screen Shot 2022-11-30 at 2 41 07 PM" src="https://user-images.githubusercontent.com/46454047/204892930-4fc3420d-1251-43b8-9615-71ae32672dd9.png">

### ARP (Address Resolution Protocol)
<img width="1462" alt="Screen Shot 2022-11-30 at 4 21 05 PM" src="https://user-images.githubusercontent.com/46454047/204910665-3bd3e643-ec52-43f8-97af-ecc767174eaf.png">


### ICMP (Internet Control Message Protocol)
* [Type 1 byte][Code 1 byte][Checksum 2 bytes]
* Type 0: Echo Reply, 8: Echo, 3: Destination Unreachable, 5: Redirect, 11: Time Exceeded

### Routing table
* netstat -r
* netstat -ano (check connection)

### UDP
<img width="1142" alt="Screen Shot 2022-12-07 at 2 14 58 PM" src="https://user-images.githubusercontent.com/46454047/206274684-bcd2bd58-c2b7-4051-83b7-c6104f9551ae.png">
* Programs: DNS server, TFTP, RIP protocol(Route to Route)

### TCP
<img width="1093" alt="Screen Shot 2022-12-07 at 2 30 46 PM" src="https://user-images.githubusercontent.com/46454047/206277700-05a82a2b-663b-412d-a5f9-6fb4d57e06f3.png">

* TCP flags: C,E(ENC-Echo),U(urgent),A(Acknowledgment),P(Push),R(Reset),S(Syn),F(Fin)
* 3Way Handshake
<img width="948" alt="Screen Shot 2022-12-07 at 2 48 50 PM" src="https://user-images.githubusercontent.com/46454047/206281176-cea1d85e-f340-45cd-a8eb-c1a5d69f9068.png">

### NAT(Network Address Translation)
* Port-forwarding






