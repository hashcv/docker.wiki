<pre>
mkdir /backup
cp /etc/sysconfig/network-scripts/ifcfg-eth0 /backup
nano /etc/sysconfig/network-scripts/ifcfg-eth0

nano /etc/sysconfig/network
NETWORKING=yes
HOSTNAME=Tech
GATEWAY=192.168.0.1
GATEWAYDEV=eth1
DNS1="192.168.0.254"
DNS2="8.8.8.8"
DNS3="8.8.4.4"

nano /etc/resolv.conf
nameserver 192.168.0.254
nameserver 8.8.8.8

service network restart

yum -y install epel-release
yum -y update

mv /etc/localtime /etc/localtime.bak
ln -s /usr/share/zoneinfo/Europe/Kiev /etc/localtime

yum install ntp ntpdate -y
ntpdate pool.ntp.org
ntpdate -bs pool.ntp.org
systemctl start ntpd
systemctl enable ntpd

vi /etc/selinux/config???
/etc/sysconfig/selinux???
SELINUX=disabled

yum install -y net-tools bind-utils mc nano man vim pv wget screen nmap netstat yum-plugin-priorities traceroute sudo iftop htop atop

sudo bash -c «echo ‘export HISTTIMEFORMAT=’%d/%m/%y %T ‘ >>/etc/bashrc»
export

useradd usr -G wheel -u 777
passwd usr
chown -R usr:usr /home/usr/
chmod 700 /home/usr/

nano /etc/sudoers
%wheel ALL=(ALL) NOPASSWD: ALL

nano /etc/ssh/sshd_config
PermitRootLogin
service sshd restart

sudo bash -c ‘echo «* soft nofile 150000″ >> /etc/security/limits.conf’
sudo bash -c ‘echo «* hard nofile 500000″ >> /etc/security/limits.conf’
sudo bash -c ‘echo «fs.file-max = 500000″ >> /etc/sysctl.conf’

reboot
