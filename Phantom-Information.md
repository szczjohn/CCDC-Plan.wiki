Legend: Words inside quotations are the commands

Words that are italicized are words that need to be changed to make the command work and the italicized word describes what the word needs to be changed to.

When there are single quotation marks (‘ ‘) inside double quotations (“ “) the command requires double quotations where the single quotations are.

Phantom is based on CentOS so I am assuming that all CentOS commands will work on Phantom.              

Reset Passwords:

Open a command prompt
Type “su” and your root password
To change the current user’s password type “passwd”,  hit enter
Then enter the new password
Confirm network information

Open command prompt
Type “ifconfig”
Enable Firewall as root

Open a command prompt
To enable the firewall type “systemctl enable firewalld”
To start the firewall type “systemctl start firewalld”
To see the status of the firewall type “systemctl status firewalld”
To list the firewall’s open ports type “firewall-cmd --list-all”
To open ports and services on the firewall
To get the already configured services that can be enabled type “firewall-cmd –get -services” to get the already configured services that can be enabled
To get the available zones type “firewall-cmd –get-zones” to get the available zones
To add a service type “firewall-cmd –zone=zone –permanent –add-service=service”
To add a port that is not already labeled as a service type “firewall-cmd –zone=zone –permanent –add-port port #/protocol”
To reload the firewall type “firewall-cmd –reload”
To confirm that the port was opened type “firewall-cmd –list-all
To close ports and services on the firewall
To close a service type “firewall-cmd –zone=zone –permanent --remove-service service
To close a port type “firewall-cmd –zone=zone –permanent –remove-port port #/protocol
To reload the firewall type “firewall-cmd –reload”
To confirm that the port was closed type “firewall-cmd –list-all
Ports that need to be open on Phantom TCP 22, TCP 80 and TCP 443
Firewall Instructions: https://linuxconfig.org/redhat-8-open-and-close-ports

Repository:

Open command prompt
To list the repositories type “yum repolist”
To view a detailed list of the repositories type “yum -v repolist”
To view a list of all the repositories available type “yum repolist all”.  This view will also tell you which repositories are disabled.
To view a list of just the enabled repositories type “yum repolist enabled”
To view a list of just the disabled repositories type “yum repolist enabled”
To see the installed packages versions and the repository type “yum list installed”
Change sshd_config file:

Open command line
To open the file type “cat /etc/ssh/ssh_config”
To edit the file type “nano /etc/ssh/ssh_config”
To change the location of the ssh_config file
type “su” then the root password
Change the directory to /etc/ssh/ by typing “cd /etc/ssh/”
List the files in the directory by typing “ls”.  This just makes sure that we are in the right location and that the ssh_config file is there.
Then type “mv ssh_config ~/location”.  I moved mine to the documents folder, so my command looked like mv hosts ~/Documents
Identify and change hosts file

Open a command prompt
The file’s location is /etc/hosts
To edit the file type “nano /etc/hosts”
To change the location of the hosts file
type “su” then the root password
Change the directory to /etc/ by typing “cd /etc/”
List the files in the directory by typing “ls”.  This just makes sure that we are in the right location and that the hosts file is there.
Then type “mv hosts ~/location”.  I moved mine to the documents folder, so my command looked like mv hosts ~/Documents
To change the Phantom dashboard admin password

This will need to be done from the Debian machine
Click on admin in the top right
Click on the change password in the top middle of the screen
Then change the password to whatever you want and hit change password
How to update the OS

Open a command prompt
In the command line type “yum check-update”
The mirrors that came up for updates were:
base: mirror.us-midwest-1.nexcess.net
extras: mirrors.tripadvisor.com
updates: us.mirror.nsec.pt
 
List users on the computer

Open a command prompt
Type cat /etc/passwd
To show just the username of the user’s type “awk -F':' '{ print $1}' /etc/passwd”
How to install an antivirus

Open a command prompt
Type “yum -y update”
Type “yum -y install epel-release
Type “yum -y update”
Type “clean all”
Type “yum -y install clamav-server clamav-data clamav-update clamav-filesystem clamav clamav-scanner-systemd clamav-devel clamav-lib clamav-server-systemd
Type “setenforce 0”
Type “setsebool -P antivirus_can_scan_system 1
Type “setsebool -P clamd_use_jit 1”
Type “getsebool -a | grep antivirus”
Type “yum -y install nano”
Type “nano /etc/clamd.d/scan.conf”
When the file opens get rid of the word example that is in the top of the document
Save the file
Type “cat /etc/passwd | grep clam”
Type “nano /etc/clamd.d/scan.conf”
Scroll down in the file and find these lines
# The daemon can work in local mode, network mode or both.
# Due to security reasons we recommend the local mode.
# Path to a local socket file the daemon will listen on.
# Default: disabled (must be specified by a user)
#LocalSocket /var/run/clamd.scan/clamd.sock
Get rid of the hashtag next to the localsocket
Save the file
Type “cp /etc/freshclam.conf /etc/freshclam.conf.bakup”
Type “sed -i -e "s/^Example/#Example/" /etc/freshclam.conf”
Type “freshclam”
Type “systemctl start clamd@scan”
Type “systemctl enable clamd@scan”
Type “systemctl status clamd@scan”
This will output the status of clamd@scan
Type “clamscan –infected –remove –recursive –exclude-dir=’^/sys’ /”
This will scan your entire machine for viruses and will take a long time
How to install NTP

Open a command prompt
Type “yum install ntp”
Type “/etc/ntp.conf”
Edit the file so that the server is 172.20.242.200.  This will point the ntp on the client to the server ntp.
Type “systemctl start ntpd.service”