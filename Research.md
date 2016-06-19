## Current Plan
~~pfsense~~

iptables

tcpdump

`LAN + WiFi -> Access Point -> Linux Machine -> Modem Router -> Internet`

The Linux machine will simply pass the traffic along, while collecting statistics

## Possible solutions
- [iptables](https://wiki.archlinux.org/index.php/iptables)
- [ipaudit](http://ipaudit.sourceforge.net/index.html)
- [httpry](https://github.com/jbittel/httpry)
- tcpdump

### Research Buffer
- QoS
- MAC address
- Device connected to AP, does end router know original MAC?
- Problem: Virtual machine comes online. Can it be linked to a user?
- Use Linux Server to authenticate users
    - Authenticate LAN?

#### Software for Linux
- conntrackd
- ~~snort~~
- ~~ntopng~~
- ~~bandwidthd~~
- ~~iftop~~
- iptraf
- ~~tcptrack~~
- ~~Netwatch~~
- ~~Trafshow~~
- ~~Cacti~~
- ~~wireshark~~
