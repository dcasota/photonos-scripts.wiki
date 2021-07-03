Photon OS
-
Photon OS 4.0 aarch64: minimal installation

IP configuration
-
cat > /etc/systemd/network/10-static-en.network << "EOF"

[Match]
Name=eth0

[Network]
DHCP=no
Address=192.168.0.9/24
Gateway=192.168.0.1
DNS=62.2.24.162
EOF

