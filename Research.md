## Current Plan
### Network Setup

`LAN -> Access Point -> Linux Machine -> Modem Router -> Internet`

### Software
- iptables for routing
- tcpdump for dumping packets
- tcptrace for packet analysis
- Own scripts for integrating and aggregating statistics

### Process
- Use `tcpdump` to create pcap file
- Analyze pcap file with tcptrace > trace_summary
- Analyze each connection from the trace_summary using tcptrace on the pcap file
- Aggregate statistics
- Purge pcap file and traces
- Repeat

## Relevant software
- [iptables](https://wiki.archlinux.org/index.php/iptables)
- [httpry](https://github.com/jbittel/httpry)
- tcpdump
- tcptrace

### Research Buffer
- Possible with only one NIC?
 - Use VLAN to achieve the following:
 - `LAN -> Router -> Linux box -> Router -> Internet`
 - `Internet -> Router -> Linux Box -> LAN`
- Define: router, access point, switch, hub, managed switch.
- Draw up network diagram of Commune

#### Software for Linux
- conntrackd
