## WireGuard for remote RDP

Client Config: [Client Config](https://github.com/T20A026/SEC-350-01-Enterprise-Network-Security/blob/main/wireguardClient.conf)

Server Config: [Server Config](https://github.com/T20A026/SEC-350-01-Enterprise-Network-Security/blob/main/wireguardServer.conf)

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
```

