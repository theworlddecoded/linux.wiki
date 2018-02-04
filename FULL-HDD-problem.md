#### This will scan the entire root directory and list them desc by size
```bash
du -shx /* 2>/dev/null | sort -n
```
#### If you want to scan a certain directory
```bash
cd /root
du -h
```
```less
248M    ./transfer
4.0K    ./.mc/cedit
24K     ./.mc
19G     ./backup/24-01-13
19G     ./backup/20-01-13
19G     ./backup/31-01-13
19G     ./backup/30-01-13
19G     ./backup/25-01-13
19G     ./backup/05-02-13
19G     ./backup/19-01-13
19G     ./backup/22-01-13
18G     ./backup/07-02-13
19G     ./backup/06-02-13
19G     ./backup/18-01-13
19G     ./backup/28-01-13
19G     ./backup/21-01-13
19G     ./backup/27-01-13
19G     ./backup/29-01-13
19G     ./backup/23-01-13
19G     ./backup/26-01-13
314G    ./backup
4.0K    ./.aptitude
4.0K    ./.cache
314G    .
```

#### Or you can use this tool
```bash
apt-get install ncdu
```