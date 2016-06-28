## 2016-06-28
- Create prototype to produce the following output
    - `local | remote | down | up`

## 2016-06-25
- Create prototype using python and dpkt
    - Outputs the following given a pcap file:
    - `src | dst | bytes`

## 2016-06-23
- Created the first prototype. see the `proto-get-connections` branch
    - It captures packets for 1 min udng `tcptrace` and the produces a
    summary using `tcptrace`
- From here we can parse that file to produce the following, ignoring the ports
    - `  1: 10.0.1.3:54750 - 192.168.1.1:80 (a2b)      385>  385<`
    - -> `10.0.1.3 | 192.168.1.1`
- Now we need a method of getting the bytes transfered for all connections
and then aggregate them.
    - Keep the pcap file.
    - Pass the pcap file to tcptrace along with the connection number
    - We now have the size for that connection
    - However there might be many connections from the same src -> dst
- **TODO:** Create algorithm for aggregating connection sizes


## 2016-06-22
- Work on prototypes
- http://etd.lsu.edu/docs/available/etd-11112011-101742/unrestricted/Thesis_Kapri.pdf
- Found thesis doing some things we want to do.
- Most software out there is either overkill or does not produce the required output
- tcpdump seems to be the right tool for capturing packets. Sticking with that.
- Using tcptrace we can now see each `local:port remote:port` connection
- However we want `local | remote | download | upload`
- One method of achieving this would be to capture packets using tcpdump
- Analyse the pcap file using tcptrace to produce a summary
- We now have a bunch of numbered connections of `x: local:port remote:port'
- We can get detailed stats by passing x and the pcap file to tcptrace
- We now know how many bytes were transfered up and down for that connection.
- We now have `source | remote | down | up`
- We can now repeat the detail analysis for each connection in the pcap file
- Then match the `source | remote` to aggregate the total down and up
- However this sounds inefficient. Does tcptrace have to analyse the entire pcap
file for each connection we want to get the bytes transfered?
- After analysis we purge the pcap and the summary file from memory
- Will need to store files in RAM in order to speed things up.
Only write summary to HDD for access by SSH
- If all this works we now have
 - `local | remote | down | up`
- Might need to make the Requirements document more detailed to define what it is
we actually need to collect and how we want to use it.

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
