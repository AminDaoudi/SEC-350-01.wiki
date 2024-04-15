Enable RDP on Windows Machine (Traveler/mgmt02)

1.) Go to settings
2.) system
3.) remote desktop then enable remote desktop (on both VMS)

Create local admin On mgmt02:

-$Password = Read-Host -AsSecureString
-New-LocalUser "name" -Password $Password -FullName "name"
-Add-LocalGroupMember -Group "Administrators" -Member "name"

DMZ-to-LAN

set firewall name DMZ-to-LAN rule 20 description 'Allow RDP'
set firewall name DMZ-to-LAN rule 20 action accept
set firewall name DMZ-to-LAN rule 20 destination address 172.16.200.11
set firewall name DMZ-to-LAN rule 20 destination port 3389
set firewall name DMZ-to-LAN rule 20 protocol tcp
commit
save


LAN-to-MGMT

set firewall name LAN-to-MGMT rule 50 action accept
set firewall name LAN-to-MGMT rule 50 description 'Allow RDP'
set firewall name LAN-to-MGMT rule 50 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 50 destination port 3389
set firewall name LAN-to-MGMT rule 50 protocol tcp 

Open RDP tunnel

Use this command on Traveler VM box:

- ssh -N -L 13389:172.16.200.11:3389 amin@10.0.17.116 
