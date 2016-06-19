## Current Plan
~~pfsense~~

iptables

`LAN + WiFi -> Access Point -> Linux Machine -> Modem Router -> Internet`

The Linux machine will simply pass the traffic along, while collecting statistics

### Research Buffer
- Software running on Linux to collect network statistics
- Using a Linux server as a simple network pass through
    - All Internet traffic passes through it, allowing us to capture data and generate statistics
- QoS
- MAC address
- Device connected to AP, does end router know original MAC?
- Problem: Virtual machine comes online. Can it be linked to a user?
- Use Linux Server to authenticate users
    - Authenticate LAN?
- Run wireshark

#### Software for Linux
- iptables
- [ipaudit](http://ipaudit.sourceforge.net/index.html)
- ~~ntopng~~
- ~~bandwidthd~~
- ~~iftop~~
- ~~iptraf~~
- ~~tcptrack~~
- ~~Netwatch~~
- ~~Trafshow~~
- ~~Cacti~~
- ~~wireshark~~
