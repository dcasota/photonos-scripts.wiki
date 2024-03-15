DRAFT

## Labsetup with Microsoft Windows + VMware By Broadcom Workstation

Import photon-hw15-5.0-dde71ec57.x86_64.ova. Remove floppy, remove CD/DVD. Configure bridged network. Altered vhw upgrade with compatibility 17.5.x.

Login, change pwd, configure ssh, login via sssh.

The following setup assumes a fully functional dhcp/ntp/dns setup.


```
cat > /etc/systemd/network/99-dhcp-en.network << "EOF99dhcp"
[Match]
Name=eth0

[Network]
DHCP=yes
IPv6AcceptRA=no

[DHCPv4]
SendRelease=yes
KeepConfiguration=no

[Route]
GatewayOnLink=true

[DHCP]
UseDNS=false
UseRoutes=true
EOF99dhcp

cp /usr/lib/systemd/network/99-default.link /etc/systemd/network/99-default.link
echo "TransmitChecksumOffload=false" >> /etc/systemd/network/99-default.link


iptables -A INPUT -p tcp --dport 2377 -j ACCEPT
iptables -A INPUT -p tcp --dport 7946 -j ACCEPT
iptables -A INPUT -p udp --dport 7946 -j ACCEPT
iptables -A INPUT -p udp --dport 4789 -j ACCEPT
iptables -A INPUT -p esp -j ACCEPT
iptables -A OUTPUT -p esp -j ACCEPT
iptables -A INPUT -p icmp -j ACCEPT
iptables-save > /etc/systemd/scripts/ip4save

systemctl stop systemd-networkd
systemctl stop systemd-networkd.socket
systemctl start systemd-networkd
```

Install and configure docker.
```
tdnf install -y docker
systemctl enable docker
systemctl start docker
docker swarm init
```

### Study case swarmpit

Simp

Install and configure swarmpit.
```
tdnf install -y git openjdk11-jre glibc
git clone https://github.com/swarmpit/swarmpit -b master
```

```
cp swarmpit/docker-compose.yml swarmpit/docker-compose.original
cat > swarmpit/docker-compose.yml << "EOFdockercompose"
version: '3.9'

services:
  app:
    image: swarmpit/swarmpit:1.9
    environment:
      - SWARMPIT_DB=http://db:5984
      - SWARMPIT_INFLUXDB=http://influxdb:8086
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /usr/lib/jvm/OpenJDK-1.11.0:/usr/lib/jvm/java-8-openjdk-amd64/jre
    ports:
      - 888:8080
    networks:
      - net
    deploy:
      placement:
        constraints:
          - node.role == manager

  db:
    image: couchdb:2.3.0
    volumes:
      - db-data:/opt/couchdb/data
    networks:
      - net

  influxdb:
    image: influxdb:2.7
    volumes:
      - influx-data:/var/lib/influxdb
      - /usr/lib/jvm/OpenJDK-1.11.0:/usr/lib/jvm/java-8-openjdk-amd64/jre
    networks:
      - net

  agent:
    image: swarmpit/agent:2.2
    environment:
      - DOCKER_API_VERSION=1.35
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - net
    deploy:
      labels:
        swarmpit.agent: 'true'

networks:
  net:
    driver: overlay
    attachable: true

volumes:
  db-data:
    driver: local
  influx-data:
    driver: local
EOFdockercompose

docker stack deploy -c swarmpit/docker-compose.yml swarmpit
```
