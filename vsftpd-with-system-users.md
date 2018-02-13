> apt-get install vsftpd

> nano /etc/vsftpd.conf

```less
# Allow anonymous FTP? (Beware - allowed by default if you comment this out).
anonymous_enable=NO
#
# Uncomment this to allow local users to log in.
local_enable=YES
```
> /etc/init.d/vsftpd restart