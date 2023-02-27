# osquery integration 
## with wazuh, on a REHL linux agent

Partner: David

Submission Video: https://drive.google.com/file/d/167yj4o-rfjr6zImtqEBf-YpOrwOXxqXa/view?usp=sharing 

Step 1: Install OS query on the Host </br>

Starting with the host system, web01, assuming its rocky:

```
curl -L https://pkg.osquery.io/rpm/GPG | tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
yum install yum-utils
yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
yum-config-manager --enable osquery-s3-rpm-repo
yum install osquery
```
![image](https://user-images.githubusercontent.com/70958837/221445059-30ff770c-6ff9-4bb2-a4ab-f552f7b0458c.png)


Step 2: 
Enter the /etc/osquery directory </br>

Create osquery.conf and append the following:
```
{
	"options": {
    	"config_plugin": "filesystem",
    	"logger_plugin": "filesystem",
    	"utc": "true"
	},
	"schedule": {
    	"system_info": {
    	"query": "SELECT hostname, cpu_brand, physical_memory FROM system_info;",
    	"interval": 60
    	},
	"processes_binding_to_ports": {
    	"query": "SELECT DISTINCT process.name, listening.port, listening.address, process.pid FROM processes AS process JOIN listening_ports AS listening ON process.pid = listening.pid;",
    	"interval": 60
    	},
   "high_load_average": {
        "query": "SELECT period, average, '70%' AS 'threshold' FROM load_average WHERE period = '15m' AND average > '0.7';",
        "interval": 900,
        "description": "Report if load charge is over 70 percent."
        },
    "low_free_memory": {
        "query": "SELECT memory_total, memory_free, CAST(memory_free AS real) / memory_total AS memory_free_perc, '10%' AS threshold FROM memory_info WHERE memory_free_perc < 0.1;",
        "interval": 1800,
        "description": "Free RAM is under 10%."
           }
     }
}

```

Step 3: Enable OS Query on wazuh agent: </br>

Open /var/ossec/etc/ossec.conf and modify the "OSQUERY INTEGRATION section :
```
<ossec_config>
    <wodle name="osquery">
        <disabled>no</disabled>
        <run_daemon>yes</run_daemon>
        <bin_path>/usr/bin</bin_path>
        <log_path>/var/log/osquery/osqueryd.results.log</log_path>
        <config_path>/etc/osquery/osquery.conf</config_path>
        <add_labels>no</add_labels>
    </wodle>
</ossec_config>

```

Step 4: Enable OS Query on Wazuh Server: </br>

Go to Wazuh > Settings > Modules and enable OSquery </br>

![image](https://user-images.githubusercontent.com/70958837/221445189-372056ec-9fc6-48e1-8bc8-d1978147a40c.png)

Step 5: Restart Wazuh agent on Host: </br>

![image](https://user-images.githubusercontent.com/70958837/221445232-f437b128-240f-467f-aa62-6c7ed3e1693d.png)

Now you should be able to see the agent reporting for ossec: </br>

![image](https://user-images.githubusercontent.com/70958837/221445252-2e6df2f6-4763-4904-a356-8ec996f7feef.png)

Go to modules > osquery > events: </br>

![image](https://user-images.githubusercontent.com/70958837/221445273-654ba762-072b-4b52-8c49-f5b18f3d4dd2.png)

Sources:
https://unixcop.com/osquery-integration-with-wazuh/ 

https://documentation.wazuh.com/current/user-manual/capabilities/osquery.html 

https://www.rapid7.com/blog/post/2016/05/09/introduction-to-osquery-for-threat-detection-dfir/ 

https://www.osquery.io/ 

Paul Gleason (Test Code)

