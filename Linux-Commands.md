# Host Enumeration:

### Get host info:
hostname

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

### Get running processes:
ss -anp

ps aux

netstat -pant