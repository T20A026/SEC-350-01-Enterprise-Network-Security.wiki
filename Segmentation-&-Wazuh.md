## Wazuh
- Wazuh was very easy to configure and set up for both the server and the client
- To install wazuh on the server I used the following download and easy install script to configure the device: 
- ```curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a```
- A ran into an issue here where I did not write down the password for the admin user, before clearing the console
- Luckily this script dumps the auto-generated creds into a .tar file in the users home directory.
- From here I used mgmt to log into the web UI using the creds i found earlier after install
- Wazuh web UI features a section where you enter the host information for the client, and server, and then it gives you a per-generated command to install and configure the Wazuh agent for that specific OS. 
- After this the two linked up and I was able to read logs including a purposely failed ssh attempt.
- **NOTE:** the wazuh agent files are stored in /var/ossec/etc/ on web01

## Usefull Wazuh Commands:

Remove agent via cli (on Wazuh):

```/var/ossec/bin/manage_agents -r 001``` Where 001 is the agent ID in the Agent

```/var/ossec/bin/agent_groups -a -g debian``` Creates a new Group named "Debian"

```/var/ossec/bin/agent_groups -a -i ID -g GROUP``` to add Agent to Group

```/var/ossec/bin/agent_groups -4 -i ID -g GROUP``` to remove Agent from Group
