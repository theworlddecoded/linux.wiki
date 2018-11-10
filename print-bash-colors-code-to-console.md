### write in console:

```bash
for x in 0 1 4 5 7 8 ;do for y in `seq 30 37`; do for z in `seq 40 47`; \
do echo -ne "\e[$x;$y;$z""m\\\e[$x;$y;$z""m\e[0;37;40m ";done;echo ;done;done;echo "";
```

![](https://i.imgur.com/zPj0A8y.png)

