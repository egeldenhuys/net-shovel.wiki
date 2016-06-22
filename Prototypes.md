**PENDING REVIEW**

----

## Forward Traffic
- Set up 2 VMs, bridged adapters to eth0 on host.
- Pass traffic from Windows VM to Linux VM and then to router

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/4/html/Security_Guide/s1-firewall-ipt-fwd.html

Router:
```
$ sysctl -w net.ipv4.ip_forward=1
$ iptables -A FORWARD -i eth1 -j ACCEPT
$ iptables -A FORWARD -o eth1 -j ACCEPT
```

packets are now being routed!

`$ iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`?

Still working, what did we just do?

## DNS
https://monoinfinito.wordpress.com/series/setting-up-a-linux-gatewayrouter-a-guide-for-non-network-admins/

`$ sudo apt-get install bind9`

no...

point windows to 8.8.8.8 and not router.

## Log Connections

http://ita.ee.lbl.gov/html/contrib/tcp-reduce.html

not working..

tcptrace

`$ sudo apt-get install tcptrace`
