Jon a few items we are testing for the CCDC

ntp scripts 
Firewall
ISP – Public
Email and Web ecommerce - Open 80, 110, 443, 25
Splunk to Phantom
Internal to Public
Mysql – 3306 and 33060 are the mysql ports – phantom ports are 
Phantom – TCP 22, TCP 80 and TCP 443 
Splunk:
9997 for forwarders to the splunk indexer
8000 for clients to the splunk
8089 for splunkd

Public/User
Port 53 to 172.20.242.200, 172.20.242.10


From Jack:
Just some thoughts...

Tim and I were talking, wondering about IP config on the "internal" segment. They have a "Public" IP, thoughts are that these are for outgoing communications to mask the real "Internal" IP of the Debian and Phantom machines.

So maybe only for outgoing coms only. These "Public" IPs are also not being scored, so maybe shut them down at the machine level once configured.
