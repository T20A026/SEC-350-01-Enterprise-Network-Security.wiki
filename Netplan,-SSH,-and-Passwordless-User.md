## Ubuntu netplan configuration:
- The following is an example of a netplan file for ubuntu:

```network:
  ethernets:
    ens160:
      dhcp4: false
      addresses: [172.16.50.4/29]
      gateway4: 172.16.50.2
      nameservers:
        addresses: [172.16.50.2]
  version: 2
```
## Passwordless User:
- Use the following line for creating a passwordless user
```sudo useradd -mk /etc/skel -s /bin/bash -d /home/jump-abijah jump-abijah```

## Passwordless SSH:
- First on the client run "ssh-keygen" and follow the prompts to create an SSH pair, and name them
- Now copy the public key created by the client, to the server with your method of choice, I used SCP due to firewall restrictions, but you could use ssh-copy-id
- Once the key is placed on the server, add it to the home directory of the user, in the directory with the name: ~/.ssh/authorized_keys
- Now enter the ssh config file on the server, located in /etc/ssh/sshd_config, set "PasswordAuthentication" to no, add "RSAAuthentication yes" and "PubkeyAuthentication yes" to the end of the file.

![image](https://user-images.githubusercontent.com/70958837/221448107-021cfd8a-0015-4af1-9d5b-982cdab5fdac.png)

- Finally restart sshd using systemctl, and your Key based SSH should be configured
- NOTE: this will disable password based ssh from other users, to the server system
