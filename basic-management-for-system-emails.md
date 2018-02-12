```
POP or IMAP = mail retrieval protocols
SMTP = mail sending protocol
```
SMTP (Simple Mail Transfer Protocol) is a TCP/IP protocol used in sending and receiving e-mail. 
However, since it is limited in its ability to queue messages at the receiving end, it is usually used with one of two other protocols, POP3 or IMAP

#### #sendmail cmd
```less
//list QUEUE
sendmail -bp
ls /var/spool/mqueue

//send emails from QUEUE
sendmail -q -v
```

#### #postfix cmd
```less
//list QUEUE
mailq

//delete QUEUE
postsuper -d ALL
```

#### pfqueue tool
```less
[q] - exit
[r] - resend the selected email
[a ; r] - try to resend 200 tagged emails
```

