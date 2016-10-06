<pre>
#Virtuozzo quick tutorial

vzpkg install template centos-7-x86_64

prlctl create ct1 --ostemplate centos-7-x86_64 --vmtype=ct

prlctl set ct14 --ipadd 89.184.66.126/23 --nameserver 89.184.64.34,89.184.64.123 --features bridge:on --netfilter=full --hostname iGov-MH-NAT --searchdomain igov.localdomain --onboot yes --autocompact on --cpus 1 --memsize 1G --swappages 1G --iopslimit 100

prlctl set ct3 --device-add hdd --size 20G  --mnt /sybase

ploop init -s 50G -f ploop1 -v 2 /vz2/hdd/ct3/backup/data -t ext4
prlctl set ct3 --device-add hdd --image /vz2/hdd/ct3/backup --mnt /backup.

prlctl list ct14 -H -oenvid | xargs -rI{} prl_disk_tool resize --size 15G --resize_partition --hdd /vz/private/{}/root.hdd/root.hds
prlctl list ct14 -H -oenvid | xargs -rI{} prl_disk_tool resize -i --hdd /vz/private/{}/root.hdd/root.hds

