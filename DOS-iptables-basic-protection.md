```bash
iptables -A INPUT -p tcp -m state --state NEW -m recent --update --seconds 3 --hitcount 20 -j DROP
```

```bash
iptables -A INPUT -p tcp --syn --dport 80 -m connlimit --connlimit-above 15 --connlimit-mask 32 -j REJECT --reject-with tcp-reset
```