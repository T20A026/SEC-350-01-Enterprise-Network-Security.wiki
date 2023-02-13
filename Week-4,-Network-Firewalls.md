## Commands used for the following updates are outlined in Week 1 Vyos overview
# FW01
## Firewall fw01 Changes:
## Created firewalls With default drop all </br>
### DMZ-to-LAN 
- Allow established
- Allow 1514, and 1515 to 172.16.200.10 (Wazuh)
### DMZ-to-WAN 
- Allow established
### LAN-to-DMZ 
- Allow established
- Allow 22 to 172.16.50.3 (Web01)
- Allow 80 to 172.16.50.3 (Web01)
### LAN-to-WAN 
- Allow established
### WAN-to-DMZ
- Allow 80 to 172.16.50.3 (web01)
### WAN-to-LAN 
- Allow established
Protocol Changes:
### Routing
- Rip interface eth2 to 172.16.50.0/29 (DMZ)
- Default Route to 10.0.17.2

# FWMGMT
## Firewall changes:
### LAN-to-MGMT
- Allow Established
- Allow 1514, 1515 to 172.16.200.10 (Wazuh)
- Allow 443, 22 to 172.16.200.10 (Wazuh)
### MGMT-to-LAN
- Allow Established
- Allow 172.16.50.0/29
- Allow 172.16.150.0/24
## Routing
- RIP on eth0 for 172.16.200.0/28 (MGMT)
- Default Route for 172.16.150.2
## DNS
- DNS Forwarding from 172.16.200.0/28 (MGMT) listening from 172.16.200.2
