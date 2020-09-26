Create user: useradd (name); passwd (name)
Add groups: groupadd (name)
Add group members: usermod -aG (groupname) (name)
Make directory: mkdir (name)
Change ownership of directory: chgrp (group name) /(directory)
Set permission for group: chmod g+W(write) /grpname
Set permission for user: chmod u+rwx /grpname
Set permission for other: chmod o-rwx (* = all files) /grpname