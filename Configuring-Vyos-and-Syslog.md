# Vyos basic configuration:
### Basic commands:
- ```configure``` enables config mode to allow for changes to the device to bee made
- ```commit``` commits the changes made to the config of the device, and patches it to running mode
- ```save``` Saves the running config for startup
- ```exit``` to leave config mode and enter the basic cmd of the VYOS OS



### Configuring IP's and Interfaces
- ```Show interfaces``` can be used to list all hardware interfaces, there mac, and what IP mode they are in
- ```delete interfaces Ethernet xxxx address dhcp``` using this with xxxx being the interface name, you can remove dhcp configs from interfaces if necessary
- ```set interfaces ethernet xxx description yyy``` allows you to change interface names xxx to the description specified in yyy
- ```set interfaces ethernet xxx address IPADDRESS/MASK``` sets the address manual to the interface xxx
- ```set protocols  static route 0.0.0.0/0 next-hop IPADDRESS``` sets a static default route for the device


### Configuring NAT:
- The following commands are used to configure NAT:
- ```set nat source rule 10 description "DESCRIPTION OF NAT ROUTE"```
- ```set nat source rule 10 outbound-interface XXX``` where XXX is the outbound interface for the router
- ```set nat source rule 10 source address IPADDRESS/MASK``` is used to set the internal network/address to be forwarded
- ```set nat source rule 10 translation address masquerade``` is used to set the NAT type to masquerading



## Configure DNS Forwarding
- Use ``````set service forwading listen-address XXXXXX`````` with x as the gateway address for the network you are forwarding on your firewall
- Use ``````set service dns forwarding allow-from XXXXXX`````` with x as the network address or specific address that you want to forward
- Use ``````set service dns forward system`````` to start the service



### Configure rsyslog on Vyos:
- Use ```set system syslog host XXX.XXX.XXX.XXX facility authpriv level info``` with XXX as the server IP, to enable authlogging to rsyslog
# Configuring RSYSLOG on Server and Client
### Basic configuration of rsyslog:
- Install rsyslog on rocky devices with ```yum install rsyslog```
- Allowing port 514 through linux firewall with firewall-cmd ```firewall-cmd --permanent --add-port=514/TCP``` + ```firewall-cmd --permanent --add-port=514/UDP```
- Test to see if this worked after restarting firewall.d using systemctl with ```netstat -tupan | grep 514```
- For the server side, open the default config file located at /etc/rsyslog.conf and comment the UDP and TCP syslog reception lines
- For the client side edit /etc/rsyslog.d/FILENAME.conf and append the following: user.notice @SERVERIP with "@" setting the mode to UDP
- Run ```logger -t test TESTTEXTFORLLOG``` to run a test and check to see if that text is stored in /var/log/messages to make sure the logger is functioning

## Configuring Routing on Vyos:
- Use ```set protocol rip interface XXX network XXX``` to configure RIP routing on vyos router between each other </br>
- Use ```set protocols static route 0.0.0.0/0 next-hop X.X.X.X``` to configure a default static route on the router </br>




