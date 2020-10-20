1) Install httpd w/ yum: sudo yum install httpd
2) Open ports on firewall: firewall-cmd --permanent --add-port=portnumber#/TCP or UDP
3) reload: firewall-cmd --reload
4) Systemctl enable httpd + start httpd