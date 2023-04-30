# Threat Hunting

## APT 22; Code name: Suckfly

### Setting up vsftp server:

This installation is assuming you are using a Ubuntu server

First update apt, and install vsftpd

```apt update```

```apt install vsftpd```

Create a new linux user, for ftp use:

```useradd -m test```

```passwd test```

To set the home directory for ftp connections use:

```sudo usermod -d /null/void/test ftp```

Now to allow user's to upload files got to the ```/etc/vsftpd.conf``` folder

Un-Comment ```write_enable=yes```

For anonymous connections, (used for exploit):

change ```anonymous_enable=NO``` to ```anonymous_enable=YES```

Now to allow anonymous users to place files pick the folder and make it world writable:

```chmod 777 folder```

Now restart vsftpd with:

```systemctl restart vsftpd.service```

Now you have a simple FTP server with an exploitable folder.

Make sure to configure a NAT rule to allow connections:

![image](https://user-images.githubusercontent.com/70958837/235375182-64abda5d-aabe-4015-9efd-ed58d1ed0f09.png)

