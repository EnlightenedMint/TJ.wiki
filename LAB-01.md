HOW TO CONNECT TO THE CYBER.LOCAL SERVER:
1. Login to Remote Student VDI
2. Open Browser
3. Go to vcenter01.cyber.local/

How to change the settings of a VSphere environment:
 Right click on the name and select the pen and paper icon
  
How to set interface IP Address (from fw01):
  1. Select 2 to set interface ip address
  2. Select 1 to pick the WAN interface
  3. Do not use DHCP to configure the WAN IPv4 Address
  4. Enter your address of 10.0.17.x, where x is your assigned /24 octet (mine is 111)
  5. You are using a 24 bit subnet mask
  6. For the WAN, your upstream gateway is 10.0.17.2
  7. Use the gateway as your IPv4 name server as well
  8. We will not be using IPv6, respond no when asked about DHCP
  9. Press <Enter> to bypass IPv6 config
  10. When asked about HTTP for the GUI, respond no
 
How to add a new local admin
  1. Search for "lusrmgr.msc" ( Local user manager)
  2. Right click and select "new user"
  3. Fill in info
  4. When completed, right click on user and click "properties"
  5. In the textboxt, type in "<location>\Administrators" where <location> is specified in the field above.
  6. Click okay
  7. Click apply
  8. Log out and log into the new administrator user.
  
Pshell Commands
  - whoami: returns the user's username
  - hostname: returns the name of the PC
  
How to Check IPv4 Network Connection Properties
  1. Right click on network icon in the taskbar
  2. Open network & internet settings
  3. Change adapter options
  4. Right click; properties; double click IPV4
  
How to ping on fw01
  1. Select 8 to get a shell
  2. Type in "ping -c 1 champlain.edu" ('-c 1' tells it to only ping once)
  3. Type "exit" to leave the command shell

Command Prompt tracert max ping:
 1. use "-h #" to tell it the max amount of hops
 EX: tracert -h 3 google.com ( Trace route to google.com over a max of 3 hops )