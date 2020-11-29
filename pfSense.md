![pfSense-Logo](https://user-images.githubusercontent.com/47792060/100550761-25ea1a80-324a-11eb-8619-afea0c9dd103.jpg)

## Testing Process 
**In this section will be rough notes of the actions I completed throughout testing. These notes will eventually be turned into an easier to digest guide**  
  
Upon initial boot, pfSense was already installed so I decided to make it the first software for testing. Below, I will list my first steps for the first configurations:
1. Reset to factory defaults
    * em0 was assigned a DHCP address of 10.0.0.34/24
2. Change the root password
    * Enter shell with option 8)
    * Type: `passwd`
    * Enter a new password
3. Connected PC to Protectli LAN
4. Navigate to 192.168.1.1 and log in with the default credentials
    * User: admin
    * Pass: pfsense
5. Complete the installation wizard and use defaults except for:
    * Change hostname to fw-pfSense 
    * Set DNS servers to Google DNS (8.8.8.8)
    * Unchecked "Block RFC1918 Private Networks"
    * Changed web admin password
    * Reboot device
6. Enable Secure Shell (sshd)
    * Login to the device via SSH for better accessibility
7. Set WAN interface IP address
    * Change address with option 2)
    * Type `1` for WAN
    * Type `n` for Configure IPv4 address WAN interface via DHCP
    * Enter the address (10.0.0.200)
    * Enter the subnet mask (24)
    * Since I am configuring the WAN interface I have to set an upstream gateway (10.0.0.1)
    * Type `n` for Configure IPv6 address WAN interface via DHCPv6
    * Enter no new IPv6 address
    * Do not revert to HTTP


