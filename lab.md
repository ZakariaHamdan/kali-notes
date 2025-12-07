# Lab Network

| Network | Subnet | Server IP | DHCP Range | Purpose |
|---------|--------|-----------|------------|---------|
| PentestNet | 172.30.1.0/24 | 172.30.1.1 | .20 - .50 | Main lab |
| HiddenNet | 10.11.12.0/24 | 10.11.12.1 | .20 - .50 | Isolated targets |
| RedTeamLab | 192.168.42.0/24 | 192.168.42.1 | .20 - .50 | AD environment |

## Hosts

| Name | IP | Network | Role |
|------|-----|---------|------|
| Kali | TBD | PentestNet | Attacker |
