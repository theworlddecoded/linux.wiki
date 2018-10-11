```less
//block IP
iptables -A INPUT -s 192.168.0.1 -p ICMP -j DROP
//unblock IP
iptables -D INPUT -s 192.168.0.1 -p ICMP -j DROP

//block FTP for this computer (local network)
iptables -I INPUT -s 192.168.0.204/32 -p tcp --dport 20:21 -j DROP 
iptables -I FORWARD -s 192.168.0.204/32 -p tcp --dport 20:21 -j DROP 
iptables -I OUTPUT -s 192.168.0.204/32 -p tcp --dport 20:21 -j DROP

//block port 80 to all computers from network except you
iptables -A INPUT -s IP_ADDRESS_HERE -p tcp --destination-port 80 -j ACCEPT
iptables -A INPUT -p tcp --destination-port 80 -j DROP 

//delete all rules
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -t nat -F
iptables -t mangle -F
iptables -F
iptables -X
