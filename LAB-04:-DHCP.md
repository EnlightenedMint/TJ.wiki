Install PuTTY:
(Disable IE ESC in local server)

***

VI:
Save and quit w/ ESC then ^ZZ

**Whenever you change or create a service configuration file, you generally need to start or restart the service involved.  This fact trips up many Linux administrators.  The systemd control program systemctl is how you start, stop and status services.** 
systemctl start dhcpd

***

Firewall:
The “firewall-cmd --list-all” option shows the default firewall that allows dhcpv6-client (not to be confused with dhcp server) and ssh.  We will add the dhcp service (as opposed to ports).
firewall-cmd --add-service=dhcp **--permanent** (--permanent saves changes otherwise changes will be lost at reboot)
firewall-cmd --reload **IMPORTANT**
Check with list after reload

WKS:
Change from static to DHCP on ethernet
Confirm changes with CMD IPCONFIG

DHCP01:
Check wks dhcp log w/ **sudo cat /var/log/messages | grep wks01-bryan 
`sudo - raises our privileges because /var/log/messages is owned by the root user.`
`cat - writes the file /var/log/messages to the screen`
`| - sends the output of the previous command to the next command`
`grep wks01-yourname - filters input for the string wks01-yourname.`

WKS:
Ipconfig /release = release DHCP
Ipconfig /renew = renew DHCP

Change lease time - 
default-lease-time:
The default time in seconds that the IP is leased
max-lease-time:
The max time in seconds that the IP is leased

