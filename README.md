# dummy_systemd_service
The goal of this project is to get familiar with systemd; creating and enabling a service, checking the status, keeping an eye on the logs, starting and stopping the service, etc.

### Steps I followed
- First, created the dummy.sh script in linux instance. I used the example dummy script which mentioned in the requirements.
- Created a dummy.service file in /etc/systemd/system directory.

```bash
# dummy.service
[Unit]
Description=Dummy Service

[Service]
WorkingDirectory=/home/ubuntu/
User=ubuntu
ExecStart=/usr/bin/bash /home/ubuntu/dummy.sh

[Install]
WantedBy=multi-user.target
```

- Next, tried to start the service using following command.

```bash
sudo systemctl start dummy.service
```

- And it suggested to reload the daemon. I reloaded the daemon using following command.

```bash
sudo systemctl daemon-reload
```

- I got **Temporary failure in name resolution** error.
- I added the hostname in the /etc/hosts file.
- After, reloaded the daemon again.
- Next, checked the service is running or not using following command.

```bash
sudo systemctl status dummy.service
```

- The service is active but it didn't run the script. It shows permission denied error to store the logs in /var/log/dummy-service.log file.
- So, I changed the dummy script to store the logs in /home/ubuntu/dummy-service.log file.
- And I restarted the service to check it is working or not.

```bash
sudo systemctl restart dummy.service
```
- It's working and store the logs in home directory.
- And I enable the service to start after the boot also using following command.

```bash
sudo systemctl enable dummy.service
```

- Next, checked the status of the service. And explored the stop and disable service command also. 

![loading...](images/dummy-service-running.png)

- Then, checked the **sudo journalctl -u dummy -f** command. It shows the logs of the dummy service.

![loading...](images/dummy-service-log.png)

To learn about systemd I used following docs. <br> 
https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units <br>
https://medium.com/@benmorel/creating-a-linux-service-with-systemd-611b5c8b91d6 

### Project Description URL
https://roadmap.sh/projects/dummy-systemd-service