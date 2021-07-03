Photon OS
-
Photon OS 4.0 aarch64: minimal installation

IP configuration
-
```
cat > /etc/systemd/network/10-static-en.network << "EOF"

[Match]
Name=eth0

[Network]
DHCP=no
Address=192.168.0.9/24
Gateway=192.168.0.1
DNS=62.2.24.162
EOF
```
Distro-Update
-
```
tdnf update -y
mkinitrd -q /boot/initrd.img-$(uname -r) $(uname -r)
```
IPtables
-
```
iptables -P INPUT DROP
iptables -A INPUT -i eth0 -p icmp -j ACCEPT
iptables -A OUTPUT -i eth0 -p icmp -j ACCEPT

iptables -A INPUT -i eth0 -p tcp --dport 22 -j ACCEPT

iptables -A INPUT -i eth0 -p tcp --dport 7575 -j ACCEPT
```

Language
-

```
tdnf install -y glibc-lang kbd glibc-i18n
de_CH ISO-8859-1 >>/etc/locale-gen.conf
de_CH.UTF-8 UTF-8 >>/etc/locale-gen.conf
locale-gen.sh
localectl set-locale LANG="de_CH.UTF-8" LC_CTYPE="de_CH.UTF-8"
localectl set-keymap de-latin1
```

NTP
-
```tdnf install -y ntp```

Add server entries (Here in Switzerland metas.ch) vi /etc/ntp.conf
```
tinker panic 0
restrict default kod nomodify notrap nopeer noquery
restrict 127.0.0.1
restrict -6 ::1
driftfile /var/lib/ntp/drift/ntp.drift

server ntp11.metas.ch
server ntp12.metas.ch
server ntp13.metas.ch
```

```
iptables -A INPUT -i eth0 -p udp --dport 123 -j ACCEPT
iptables-save >/etc/systemd/scripts/ip4save
ip6tables-save >/etc/systemd/scripts/ip6save
systemctl enable ntpd
systemctl start ntpd
```

Virtualhere
-
```
tdnf install -y wget usbutils
mkdir /usr/local/sbin
curl https://raw.githubusercontent.com/virtualhere/script/main/install_server | sudo sh
```