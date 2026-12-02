**Quick reference:** Important commands used to install and start Splunk  
on Ubuntu 24.04.5 LTS.

------

Open the Downloads folder.

```
cd ~/Downloads
```

---

List files with details and readable file sizes.

```
ls -lh
```

---

Install a local Debian package. Replace `package.deb` with the actual  
package filename.

```
sudo apt install ./package.deb
```

---

Check whether the Linux user `splunk` exists.

```
id splunk
```

---

Check the owner and permissions of the Splunk installation folder.

```
ls -ld /opt/splunk
```

---

Set the Splunk installation files to be owned by the `splunk` user and  
group.

```
sudo chown -R splunk:splunk /opt/splunk
```

---

Start Splunk as the dedicated `splunk` Linux user and accept the  
license.

```
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
```

---

Stop Splunk as the dedicated `splunk` Linux user.

```
sudo -u splunk /opt/splunk/bin/splunk stop
```

****

To start and stop splunk.

```
sudo splunk /opt/splunk/bin/splunk start
```

```
sudo splunk /opt/splunk/bin/splunk stop
```

****
To see the status of the splunk lunux user.

```
sudo splunk /opt/splunk/bin/splunk status
```

---

Configure Splunk to start automatically through systemd. Stop Splunk  
before running this command.

```
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk -group splunk
```

---

Enable the Splunk service to start automatically when Ubuntu boots.

```
sudo systemctl enable Splunkd.service
```

---

Start the Splunk service now.

```
sudo systemctl start Splunkd.service
```

---

Check the Splunk service status.

```
sudo systemctl status Splunkd.service
```

---

Open Splunk Web in your browser.

```
http://localhost:8000
```

---

**Important:** Run Splunk under the Linux user `splunk`, not as `root`.  
The Linux `splunk` account and Splunk Web's `admin` account are separate  
accounts.