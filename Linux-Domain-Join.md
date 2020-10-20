Install realmd: sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

Join the domain: realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list
