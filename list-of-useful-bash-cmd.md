```less

// Uncomplicated firewall status
ufw status

//send message to all connected users
wall "message here"

//files modified today , without the hidden ones sorted desc by modify date
find . -not -path '*/\.*' -type f -mtime -1 -printf '%t %p \n' | more | sort -r

//free the server memory
sync; echo 1 > /proc/sys/vm/drop_caches

//check your system 32/64 bit
getconf LONG_BIT

//copy directory & rename it
cp -Rb /var/www/olala /var/www/hula
cp -irp html html_backup

//list the network connections of your running serveres
netstat -nptl
netstat -n -a | grep 3306

//HDD partitions information
lsblk

//HDD space
df -h

//directory size in bytes
du -sh folder/

//list of opened ports
lsof -i -n -P
netstat -tulpn

//search for "hello" inside current folder (all files)
grep -n "hello" *

// package information (version installed)
apt-cache policy nginx

// shows the free memory and swap 
free -h

// shows service status if running/PID etc ...
systemctl status mysql.service

//create folder with date in name
mkdir folder_`date +%e-%m-%y`

//write in crontab
crontab -l | { cat; echo "10 * * * * echo Hello"; } | crontab -

//search for the index.php file inside /var/www/
find /var/www/ -name index.php

//some kind of a "top"
watch -n 1 'ps -e -o pid,uname,cmd,pmem,pcpu --sort=-pmem,-pcpu | head -15'

//uninstall package and remove it
apt-get remove package_name --purge

//execute command and print result every 1 second
watch -n 1 ps xu

//replace 2014 with 2015 for all the files
rename -v 's/2014/2015/' *

//replace 0-9a-z with nothing for all the .jpg files
rename -v 's/[0-9a-z]+//i' *.jpg

//fix a broken zip archive
zip -FF broken_archive.zip --out fixed_archive.zip

//print socket statistics
ss
ss -tulpn

//Active Internet connections (only servers)
netstat -tulpn

//display the tree of that directory
tree

//ubuntu package manager
aptitude install gcc

//open a fost HTTP server
python -m SimpleHTTPServer

//print content of file with line numbers
nl fisier.txt

//who is using this port
fuser -v 9000/tcp

//something cool
pstree

//check when the root password has been changed
chage -l root

//get only bg12,bg192,bg102 names from files order them and unique
grep -ohr 'bg[0-9]\+' * | sort | uniq

// some mount cmds
mount -t ntfs /dev/sdb1/media
mount /dev/sbd1/mnt/Storage

```