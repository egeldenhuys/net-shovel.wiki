## Current Plan
~~pfsense~~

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
- http://www.binarytides.com/linux-commands-monitor-network/
- http://dynacont.net/documentation/linux/network_monitoring/
- ntopng
- bandwidthd
- iptables
- iftop
- iptraf
- tcptrack
- Netwatch
- Trafshow
- Cacti
- ipaudit
- wireshark

### Links

#### iptables, routing on linux
- http://www.revsys.com/writings/quicktips/nat.html
- http://www.karlrupp.net/en/computer/nat_tutorial
- https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/4/html/Security_Guide/s1-firewall-ipt-fwd.html
- https://serverfault.com/questions/431593/iptables-forwarding-between-two-interface
- https://serverfault.com/questions/267580/linux-routing-traffic-between-two-networks-with-iptables
- https://askubuntu.com/questions/95199/two-network-cards-and-ip-forwarding
- http://www.tecmint.com/setup-linux-as-router/
- http://ubuntuforums.org/showthread.php?t=2208329
- https://www.digitalocean.com/community/tutorials/how-to-forward-ports-through-a-linux-gateway-with-iptables
- https://linuxpoison.blogspot.co.za/2009/02/how-to-configure-linux-as-internet.html
- http://www.linuxnix.com/how-to-implement-ip-forwarding-in-linux/
- http://www.tldp.org/HOWTO/IP-Masquerade-HOWTO/ipmasq-background2.5.html

#### pfsense
- http://hubpages.com/technology/Monitoring-Internet-Usage-With-LightSquid-and-pfSense
- https://elijahpaul.co.uk/monitoring-pfsense-2-1-logs-using-elk-logstash-kibana-elasticsearch/
- https://forum.opnsense.org/index.php?topic=637.0
- http://www.squidworks.net/2012/08/pfsense-2-0-limiting-users-upload-and-download-speeds-by-limiting-bandwidth/
- http://hubpages.com/technology/How-to-Configure-Deep-Packet-Inspection-Using-pfSense
- https://doc.pfsense.org/index.php/Using_Captive_Portal_with_FreeRADIUS#Accounting_with_Captive_Portal
- http://www.ntop.org/products/traffic-analysis/ntop/
- https://doc.pfsense.org/index.php/FreeRADIUS_2.x_package
- http://www.rocainet.com/2014/03/setup-and-configure-freeradius-on.html
- https://doc.pfsense.org/index.php/HOWTO_enable_SSH_access
- http://hubpages.com/technology/How-to-Access-pfSense-Remotely-Using-SSH
- https://doc.pfsense.org/index.php/Installing_FreeBSD_Packages
- https://doc.pfsense.org/index.php/Setup_Snort_Package

- https://doc.pfsense.org/index.php/Limiters
- https://serverfault.com/questions/156143/limited-bandwidth-and-transfer-rates-per-user
- http://www.shorewall.net/Accounting.html
