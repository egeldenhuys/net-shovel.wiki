## Current Plan
### Network Setup

`LAN -> Access Point -> Linux Machine -> Modem Router -> Internet`

### Software
- iptables for routing
- tcpdump for dumping packets
- python and dpkt for parsing pcap file and generating statistics

### Process
- Use `tcpdump` to create pcap file
- Analyze pcap file with dpkt > tmp_summary
- Aggregate statistics
- Purge pcap file
- Repeat

## Relevant software
- [iptables](https://wiki.archlinux.org/index.php/iptables)
- tcpdump

### Research Buffer
- Possible with only one NIC?
 - Use VLAN to achieve the following:
 - `LAN -> Router -> Linux box -> Router -> Internet`
 - `Internet -> Router -> Linux Box -> LAN`
