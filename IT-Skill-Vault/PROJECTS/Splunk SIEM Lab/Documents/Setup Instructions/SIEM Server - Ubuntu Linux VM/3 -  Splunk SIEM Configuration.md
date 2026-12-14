
****
### Configure Splunk Receiving port
- Open splunk interface and login the administrator account
- Settings -> Forwarding and Receiving
- Under `receive data`, click configure receiving 
- Click **New Receiving Port**, then enter `9997`
- Save

****
### Identify Splunk Server Address
- Terminal: `ip addr`
- Get the ip address

**Expected output is something like this:**
```
Network Interface: wxxxxxx0
IPv4 Address: 192.168.xxx.xxx
Subnet: 192.xxx.xxx.0/24
```
****
### Identify Splunk Receiving Service
- Terminal `sudo ss -tulnp | grep 9997`

**Expected output:**
```
user@Thinkpad:~$ sudo ss -tulnp | grep 9997
[sudo] password for noel: 
tcp   LISTEN 0      128                                0.0.0.0:9997       0.0.0.0:*    users:(("splunkd",pid=2736,fd=163))  
```

****
### Check Ubuntu Firewall Status
- Terminal `sudo ufw status`

If UFW is active, allow port `9997`
```
sudo ufw allow 9997/tcp
```

If UFW is inactive, you don't need to add this rule right now.
****



