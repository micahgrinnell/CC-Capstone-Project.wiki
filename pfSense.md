
***

![pfSense_logo](https://cms.bdkinc.com/uploads/_/originals/5734d8e1-eff3-4779-b768-f7458eb1fcd6.png)

***

## Overview
Based on FreeBSD (an open-source Unix-like OS), pfSense is one of the most commonly used networking operating system. This can be attributed to its open-source format and easy to understand web interface. At a size of just 1GB and free of cost, pfSense is the powerhouse for most minimal networking systems. Don't let its size fool you, it has a long list of available firewall, VPN, and intrusion prevention features. (A list of applications and services can be found at [this link](https://www.netgate.com/solutions/pfsense/features.html)). On top of its widely available features, pfSense has extensive documentation easily accessible to anyone. 

Overall, pfSense is the perfect operating system for network beginners and professionals. It's packed with features, documentation, and useful tools that can fit any small network requirements. Below, I will dive deeper into pfSense's best features as well as any shortcomings I have found during my research and testing. Following that section will be my steps for installation and configuration on a new system. Finally, I will list my scripts, their uses, how to use them, and download links. 

## Pros and Cons
![pros and cons](https://user-images.githubusercontent.com/47792060/107886452-ee485180-6ecd-11eb-97d8-e0f151f3b238.PNG)

## Startup & Configuration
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
    * **Web GUI upon completion:**   
![pfSenseWEBGUI](https://user-images.githubusercontent.com/47792060/100551406-3dc39d80-324e-11eb-9407-93e11cd51722.PNG)
6. Enable Secure Shell (sshd)
    * Login to the device via SSH for better accessibility
    * **pfSense management menu accessed via SSH:**  
![pfSense SSH2](https://user-images.githubusercontent.com/47792060/100551268-6ac38080-324d-11eb-87a5-9ca16e36de2d.PNG)  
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
8. Set NAT forwarding Rule
    * Login to web GUI
    * Firewall > NAT 
    * Hybrid Outbound Nat > Save
    * Click add new mapping
    * Interface: WAN
    * Protocol: any
    * Source: Network | 192.168.1.0/24
    * Destination: any
    * Address: Interface Address
    * Click Static Port
    * Description: "LAN to WAN NAT"
    * Save
9. Update system
    * My version of pfSense was 2.3.3 and the current version is now at 2.4 so some updates were required
    * Prior NAT rule is required to connect to necessary update repositories 
    * Back to web GUI
    * System > Update > Update Settings
    * Set version to 2.3.X (NOT developer)
    * Save and reboot for good measure
    * In pfSense menu select option 13)
    * Proceed with upgrade
10. Update again
    * My system only updated to 2.3.5 the first time so I had to update again
    * Set Branch version to 2.4.4
    * Complete update and reboot
11. Save and upload config.xml to Github 
## Scripts

