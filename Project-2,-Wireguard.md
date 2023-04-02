## WireGuard for remote RDP

Client Config: [Client Config](https://github.com/T20A026/SEC-350-01-Enterprise-Network-Security/blob/main/wireguardClient.conf)

Notes: The Routing Lines in this file, are configured to route RDP traffic on 3389 to the MGMT system at 172.16.200.11. Also change the port used if not default

Server Config: [Server Config](https://github.com/T20A026/SEC-350-01-Enterprise-Network-Security/blob/main/wireguardServer.conf)

Notes: Change the Public address, and the port used here

***

Command List for installation:
```py
apt install wireguard
cd /etc/wireguard

#Generate server keys, and change permissions for extra security
wg genkey | sudo tee /etc/wireguard/private.key
sudo chmod go= /etc/wireguard/private.key
sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key

#Generate client keys
wg genkey | sudo tee /etc/wireguard/clientprivate.key
sudo cat /etc/wireguard/clientprivate.key | wg pubkey | sudo tee /etc/wireguard/clientpublic.key

#Restart, Enable, and check the status of the wg0 interface, with systemctl
systemctl enable wg-quick@wg0.service
systemctl restart wg-quick@wg0.service
systemctl status wg-quick@wg0.service
```

***

The Client Public key, is to be used in the [Peer] section of the server configuration

The Client Private key is in the [Interface] section of the client configuration

The Server Public key, is to be used in the [Peer] section of the Client configuration

The Server Private Key is to be used in the [Interface] section of the Server Configuration

