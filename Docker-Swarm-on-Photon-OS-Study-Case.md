DRAFT

## x86_64 lab setup with Microsoft Windows + VMware By Broadcom Workstation

Microsoft Windows 11, VMware By Broadcom Workstation 17.5.1

Import photon-hw15-5.0-dde71ec57.x86_64.ova. Remove floppy, remove CD/DVD. Configure bridged network. Altered vhw upgrade with compatibility 17.5.x.

Login, change password, configure ssh, login via ssh.

Optional: `tdnf update -y`. Update to 6.1.79.

Optimize dhcp configuration, e.g.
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

# see https://github.com/vmware/photon/issues/1321#issuecomment-1112158237
cp /usr/lib/systemd/network/99-default.link /etc/systemd/network/99-default.link
echo "TransmitChecksumOffload=false" >> /etc/systemd/network/99-default.link

systemctl stop systemd-networkd
systemctl stop systemd-networkd.socket
systemctl start systemd-networkd
systemctl restart systemd-resolved
```

Install and configure docker. Initialize swarm.
```
# see https://github.com/vmware/photon/issues/1321
iptables -A INPUT -p tcp --dport 2377 -j ACCEPT
iptables -A INPUT -p tcp --dport 7946 -j ACCEPT
iptables -A INPUT -p udp --dport 7946 -j ACCEPT
iptables -A INPUT -p udp --dport 4789 -j ACCEPT
iptables -A INPUT -p esp -j ACCEPT
iptables -A OUTPUT -p esp -j ACCEPT

# Allow icmp (ping)
iptables -A INPUT -p icmp -j ACCEPT

iptables-save > /etc/systemd/scripts/ip4save

tdnf install -y docker apparmor-parser
systemctl enable docker

systemctl start docker
docker swarm init
```

Check the docker setup.
```
cd $HOME
tdnf install -y curl
curl https://raw.githubusercontent.com/docker/docker/master/contrib/check-config.sh > check-config.sh
chmod a+x ./check-config.sh
./check-config.sh
```

All entries should be enabled, and the following entries are declared as missing.
```
- CONFIG_MEMCG_SWAP: missing
    (cgroup swap accounting is currently enabled)
[...]
  - "zfs":
    - /dev/zfs: missing
    - zfs command: missing
    - zpool command: missing
```
ZFS is missing and acceptable so far.

Add nodes to the docker swarm.

Check the output of journalctl. Investigate in issues.

The following use case assumes a fully functional dhcp/ntp/dns/docker-swarm setup.

## Study Case Swarmpit

In this study case, a tool named swarmpit is used. It is available on https://swarmpit.io.  

Running Swarmpit as specified with `docker run -it --rm --name swarmpit-installer --volume /var/run/docker.sock:/var/run/docker.sock swarmpit/install:1.9` does not work out-of-the-box on Photon OS. It fails with out-of-memory messages.

Using the manual installation with `git clone https://github.com/swarmpit/swarmpit -b master`, `docker stack deploy -c swarmpit/docker-compose.yml swarmpit` and `journalctl -f` exposes the following:

```
Mar 15 13:25:28 photon-machine kernel: __vm_enough_memory: pid: 2346, comm: java, no enough memory for the allocation
Mar 15 13:25:28 photon-machine kernel: __vm_enough_memory: pid: 2346, comm: java, no enough memory for the allocation
Mar 15 13:25:28 photon-machine kernel: __vm_enough_memory: pid: 2346, comm: java, no enough memory for the allocation
Mar 15 13:25:28 photon-machine kernel: __vm_enough_memory: pid: 2346, comm: java, no enough memory for the allocation
Mar 15 13:25:28 photon-machine audit[2298]: ANOM_ABEND auid=4294967295 uid=0 gid=0 ses=4294967295 subj=unconfined pid=2298 comm="java" exe="/usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java" sig=11 res=1
```

The service description `docker-compose.yml` contains e.g. influxdb. `docker run -it --rm --name influxdb influxdb:1.7 /bin/bash` shows that there is no java component included. This has to be provided by the underlying os. There are little difficulties e.g. openjdk8-jre isn't available on Photon OS 5.0, and the path required is different than e.g. in Ubuntu.

Components needed for Java:
- E.g. openjdk11-jre and glibc
- In the service description `docker-compose.yml` we will include `/usr/lib/jvm/OpenJDK-1.11.0:/usr/lib/jvm/java-8-openjdk-amd64/jre` to make Java available to influxdb.

First, let's install Swarmpit 1.9.
```
tdnf install -y git openjdk11-jre glibc
git clone https://github.com/swarmpit/swarmpit -b 1.9
```

Modify the service description `docker-compose.yml`.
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

In comparison to the original, there a a few more changes:
   - version 3.9
   - no deploy resources limits and reservations
   - no agent deploy mode global

Even with the Java modification, the start of the influxdb container produces a crash. Without the deploy resources limits and reservations, and applying 8 GB ram, influxdb starts successfully.

To verify: Using the manual installation with original docker-compose.yml and version 3.9, `docker stack deploy -c swarmpit/docker-compose.yml swarmpit` does not work, because of the agent deploy mode global. It fails with `failed to update service swarmpit_agent: Error response from daemon: rpc error: code = Unimplemented desc = service mode change is not allowed`.

Check with `journalctl -f` if there are any other issues. For instance, with DHCP avoid bridged binding to VMware By Broadcom Workstation for docker swarm using
- Wifi adapter
- usb-2-ethernet-adapter
I haven't found out why those docker swarm setups with dhc/ntp/dns in cascade with Microsoft Windows 11 networking + VMware Workstation 17.5.1 networking + vhw21 + Photon OS 5.0 networking on Linux kernel 6.1.79 + Docker networking are not stable enough.


## Useful commands

```
docker swarm init
docker node ls
docker swarm leave --force

docker stack deploy -c swarmpit/docker-compose.yml swarmpit
docker start ls
docker stack rm swarmpit

docker service ls
docker service logs swarmpit_app
docker service logs swarmpit_influxdb
docker service logs swarmpit_db
docker service logs swarmpit_agent
```



