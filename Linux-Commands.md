# Host Enumeration:

### Get host info:
hostname

### Get installed application list:
dpkg -l

### Get mounted drives:
cat /etc/fstab

### Get user info:
id

whoami

### Get network interface info:
ip -a

ifconfig

### Get firewall info: 
ls -lah /etc/iptables/rules.*

cat /etc/iptables/rules.v4

### Get scheduled tasks:
ls -lah /etc/cron*
sudo crontab -l

### Get running processes:
ss -anp

ps aux

netstat -pant

### Find writable file(s):
find / -writable -type d 2>/dev/null

