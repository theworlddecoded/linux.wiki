#### _files modified today , without the hidden ones sorted desc by modify date_

```bash
find . -not -path '*/\.*' -type f -mtime -1 -printf '%t %p \n' | more | sort -r
```
#### _local system uptime & users connected_
```bash
w
```

{comment}Linux version information (RELEASE/CODENAME/DESCRIPTION ... etc ...) {.comment}
{cmd}cat /etc/*release{.cmd}
{comment}free the server memory{.comment}
{cmd}sync; echo 1 > /proc/sys/vm/drop_caches{.cmd}
{comment}check your system 32/64 bit{.comment}
{cmd}getconf LONG_BIT{.cmd}
{comment}copy directory & rename it{.comment}
{cmd}cp -Rb /var/www/olala /var/www/hula{.cmd}
{cmd}cp -irp html html_backup{.cmd}
{comment}list the network connections of your running serveres{.comment}
{cmd}netstat -nptl{.cmd}
{comment}directory size in bytes{.comment}
{cmd}du -sh folder/{.cmd}
{comment}list of opened ports{.comment}
{cmd}lsof -i -n -P{.cmd}
{cmd}netstat -tulpn{.cmd}
{comment}search for "hello" inside html folder (all files){.comment}
{cmd}grep "hello" html/*{.cmd}
{comment}folder with date in name{.comment}
{cmd}mkdir folder_`date +%e-%m-%y`{.cmd}
{comment}write in crontab{.comment}
{cmd}crontab -l | { cat; echo "10 * * * * echo Hello"; } | crontab -{.cmd}
{comment}search for the index.php file inside /var/www/{.comment}
{cmd}find /var/www/ -name index.php{.cmd}
{comment}some kind of a "top"{.comment}
{cmd}watch -n 1 'ps -e -o pid,uname,cmd,pmem,pcpu --sort=-pmem,-pcpu | head -15'{.cmd}
{comment}uninstall package and remove it{.comment}
{cmd}apt-get remove package_name --purge{.cmd}
{comment}execute command and print result every 1 second{.comment}
{cmd}watch -n 1 ps xu{.cmd}
{comment}replace 2014 with 2015 for all the files{.comment}
{cmd}rename -v 's/2014/2015/' *{.cmd}
{comment}replace 0-9a-z with nothing for all the .jpg files{.comment}
{cmd}root@server:~# rename -v 's/[0-9a-z]+//i' *.jpg{.cmd}
{comment}fix a broken zip archive{.comment}
{cmd}zip -FF broken_archive.zip --out fixed_archive.zip{.cmd}
{comment}print socket statistics{.comment}
{cmd}ss{.cmd}
{comment}display the tree of that directory{.comment}
{cmd}tree{.cmd}
{comment}ubuntu package manager{.comment}
{cmd}aptitude install gcc{.cmd}
{comment}open a fost HTTP server{.comment}
{cmd}python -m SimpleHTTPServer{.cmd}
{comment}print content of file with line numbers{.comment}
{cmd}nl fisier.txt{.cmd}
{comment}who is using this port{.comment}
{cmd}fuser -v 9000/tcp{.cmd}
{comment}something cool{.comment}
{cmd}pstree{.cmd}
{comment}check when the root password has been changed{.comment}
{cmd}chage -l root{.cmd}
{comment}get only bg12,bg192,bg102 names from files order them and unique{.comment}
{cmd}grep -ohr 'bg[0-9]\+' * | sort | uniq{.cmd}