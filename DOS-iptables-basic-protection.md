```bash
iptables -A INPUT -p tcp -m state --state NEW -m recent --update --seconds 3 --hitcount 20 -j DROP
```