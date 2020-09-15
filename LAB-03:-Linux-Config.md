Open GUI: nmtui
-
2) Edit ipv4 ( Make sure to add /24 )

systemctl restart network if IP doesn't show

Create priv. user:
-
useradd (name)
passwd (name)
Admin priv:
usermod -aG wheel (name) [wheel = admin g.]

Sudo -i = go to root

Remote access (pwrshell):
-
ssh name@dhcp01-name
Type yes then type password

Commands:
-
* pwd = show present directory
* cd /home = go to directory (home)
*    ls = list contents in directory
* cd .. = go to parent directory
*    ls -l = long list of files and directories
* man hier = manual for hiera.
* cd ~ = go home dir.
* mkdir (name) = make a directory
* yum instal -y (pck) = install pckg
* groups = show groups user is in
* sudo -i = become root
* whoami = what user logged in
* ls -la = show hidden files

* cat /dev/null > ~/.bash_history