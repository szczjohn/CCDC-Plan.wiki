CCDC Assignment requires the Downloading and Installation of cent0S6

 During Installation, I use the basic Storage Devices

 Discard any Data that was in the system option was selected

 Host name as root was chosen

 Password is !Password123

 Chicago Central time zone was selected.

 I copy the live image to hard drive

 Restarted the machine and sign the user license agreement

 Synchronizes date and time over the internet.

How to change the password on cent0S6 Machine.

 $ passwd

o This will prompt you to the current user password

o Type in the current UNIX password

 $ sudo su passwd

o This will prompt you to the new password window

o Confirm the password by retyping it.

How to update the cent0S6

 # Yum update: Use the yum update command. This would be approximately 45 seconds to one

minute.

Edit firewall rules and chains in firewall.out and save the file

# vi firewall.out

Apply Iptables:

# iptables -restore < firewall.out

Example iptables commands (IP, IP Range, Port Blocks)

# iptables -A INPUT -s 10.10.10.10. -j DROP

# iptables -A INPUT -s 10.10.10.0/24 -j DROP

# iptables -A INPUT -p tcp –dport ssh -s 10.10.10.10 -j DROP

# iptables -A INPUT -p tcp –dport ssh -j DROP