## 2016-06-22
- Work on prototypes
- http://etd.lsu.edu/docs/available/etd-11112011-101742/unrestricted/Thesis_Kapri.pdf

## 2016-06-21
- Purge research document
- MAC can be used to identify devices on the LAN. However if the devices
are behind a router/switch(?) the MAC seen at the end will be the MAC of
the router.
    - EG: evert-box sends to MAC of evert-red-PC.
- There is a difference between a router and a switch!
- See https://serverfault.com/questions/347698/ethernet-frames-what-are-the-source-and-destination-mac-addresses

### Authentication
- Possible solution for authentication:
- User uses web portal to authenticate with server. Server then adds
them to firewall. They can then connect
- Captive portal. Once they auth, allow their outgoing and incoming connections.
- Will need to be based on IP.
- How to detect when their IP changes?
- Should not disrupt the user's regular browsing pattern and cut off active downloads.


## 2016-06-19
- Tried to build ntopng on Linux Mint. Almost gave me cancer.
- Investigating software
- iptables seems to be good. ip Accounting
- Try to use tcpdump to do stuff

## 2016-06-15
- Create bandwidth-monitor program for displaying bandwidth throughput on LAN -> Internet (No WiFi!)
- Install pfsense in Virtualbox for testing
- pfsense does support ntopng. Seems to be overkill for this purpose.
- What is our purpose? What do we want to collect?
    - Defined what we want to collect. Now how do we collect it?
- Research pfsense statistic collection software
    - There seems to be no suitable software to do what I want.
- Scratching pfsense
- Update Requirements
- How will we know that Bob owns devices X, Y and Z?
    - X: IP, MAC
    - IP can change at any time. DHCP is required
    - MAC can be spoofed
    - We will assume that MAC address stays constant
    - As time progresses we can start linking MAC addresses or IP with actual people.
        - Bob owns x, y and z. So group those connections under his name
- Problem: Virtual machine comes online. Can it be linked to a user?
