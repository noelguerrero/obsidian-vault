### Issue 1 --- Splunk could not create log directories or write first-install log

**Observe output**
```
Warning: cannot create "/opt/splunk/var/log/splunk"
Warning: cannot create "/opt/splunk/var/log/introspection"
Warning: cannot create "/opt/splunk/var/log/watchdog"
Warning: cannot create "/opt/splunk/var/log/client_events"

Could not open log file "/opt/splunk/var/log/splunk/first_install.log" for writing (13).
```

Error `(13)` indicates permission denied. The `splunk` account did not  
have the required write access to parts of the installation tree.

**Troubleshoot**
```
sudo chown -R splunk:splunk /opt/splunk
```

After correcting ownership, Splunk was reported as running in a later  
command sequence.

****
### Issue 2 --- Tried to enable boot-start while Splunk was running

**Observed output**
```
splunk is currently running, please stop it before running enable/disable boot-start
```

Splunk's boot-start configuration command requires Splunk to be stopped  
first.

**Troubleshoot**
Stop Splunk:
```
sudo -u splunk /opt/splunk/bin/splunk stop
```

Then register boot-start
```
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk -group splunk
```

Only after the service unit is created should systemd be used to enable  
and start it.

****
### Issue 3 --- systemd could not find `Splunk.service` or `Splunkd.service`

**Observe Output:**
```
Failed to enable unit: Unit file Splunk.service does not exist.
```

The systemd service unit had not yet been created by Splunk's boot-start  
setup. Calling `systemctl enable` before registering boot-start  
therefore failed.

**Correct Command Order**
```
sudo -u splunk /opt/splunk/bin/splunk stop
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk -group splunk
sudo systemctl enable Splunkd.service
sudo systemctl start Splunkd.service
sudo systemctl status Splunkd.service
```

The unit name must match the service file generated on the machine. This  
lab's instructions use `Splunkd.service`; verify the generated unit if  
systemd still reports that it cannot find it.
