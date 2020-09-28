1) vi /etc/ssh/sshd_config
2) Look using /Permit
3) Delete # on "PermitRootLogin"
4) Change yes to no
5) :wq!
6) Restart ssh service: service sshd restart