## Current Plan

### Network Setup

`LAN/WiFi -> Access Point -> Linux Machine -> Modem Router -> Internet`

### Software
- iptables for routing
- tcpdump for dumping packets
- Something for gathering statistics based on dumped packets

### Process
- Dump packets to RAM, periodically inspect the packets, collecting statistics
and returning a summary
- Combine the summary for the packets with the overall summary
- Remove old packet capture files from memory
- Need to transition the capture as to not lose any packets

## Relevant software
- [iptables](https://wiki.archlinux.org/index.php/iptables)
- [ipaudit](http://ipaudit.sourceforge.net/index.html)
- [httpry](https://github.com/jbittel/httpry)
- tcpdump

### Research Buffer
- QoS
- Possible with only one NIC?
- What information does a packet contain?
- Define: router, access point, switch, hub, managed switch.
- Draw up network diagram of Commune

#### Software for Linux
- conntrackd
- iptraf
