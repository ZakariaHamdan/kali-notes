# Commands

## VirtualBox

```bash
vboxmanage dhcpserver add --network=PentestNet --server-ip=172.30.1.1 --lower-ip=172.30.1.20 --upper-ip=172.30.1.50 --netmask=255.255.255.0 --enable

vboxmanage dhcpserver modify --network=RedTeamLab --set-opt 6 192.168.42.40

vboxmanage list dhcpservers
```
