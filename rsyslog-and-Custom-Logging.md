## Showing Full Time Details On rsyslog
- This is for each client on the network, that is being logged
- Edit the */etc/rsyslog.conf* file and comment the $ActionFileDefaultTemplate RSYSLOG_TraditonalFileFormat, or similar line
- Restart the rsyslog.service and test with logger -t test TESTEMESSAGE
## Syslog Custom Config
- First you need to disable the default configs, be re-commenting the lines in */etc/rsyslog.conf*
- Next grab/write the new configuration file, the following link is an example:
- https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf 
- Here you can set the listen port, the type, and rules, along with the way logs are stored, in this case making directories for the clients and logs for types. Place this in */etc/rsyslog.d/* and name it, when done remember to restart rsyslog
- To enable authentication logging on clients add *authpriv.* @(rsyslogip) in the */etc/rsyslog.d/XXXX.conf*
