# Host Enumeration:

### Get host info:
hostname
unix-privesc-check

### Get Linux environment variables:
env

echo $PATH

### Get Linux version:
cat /etc/issue

cat /etc/os-release

uname -a

### Get installed application list:
dpkg -l

### Get mounted drives:
cat /etc/fstab

lsblk

### Get loaded kernel modules:
lsmod
/sbin/modinfo <module_name>

### Find SUID-marked binaries:
find / -perm -u=s -type f 2>/dev/null

### Get user info:
id

sudo -l

whoami

### Get network interface info:
ip a

ifconfig

routel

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

### Get file contents:
cat <file_name>

strings <file_name>

### Inspecting Service Footprints
watch -n 1 "ps aux | grep pass"

### Network Packet Capture:
sudo tcpdump -i <interface_name> -A | grep "pass"