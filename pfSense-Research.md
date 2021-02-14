![pfSense-Logo](https://user-images.githubusercontent.com/47792060/100550761-25ea1a80-324a-11eb-8619-afea0c9dd103.jpg)  
_PSA: This page's content and layout is **temporary**_
## About
pfSense is an open-source routing and firewall software based on FreeBSD. Conveniently, it is also free to download for anybody, all one needs is a USB drive with at least 1 GB. It is most commonly configured and customized using it's easily accessible web interface. A list of available services and features can be found [here](https://www.netgate.com/solutions/pfsense/features.html).
  
I have some experience in pfSense from courses I took during my second and third year at Champlain College. It is extremely easy to use and understand, and on top of this, there is extensive documentation available. Playing around with pfSense has proven to be exciting because it's so accessible to even the least experienced user. 
  
### This page will be a collection of everything related to pfSense and my project. The sections will go as follows:
1. **Startup & Configuration**
    * A preliminary guide on how to install the software onto the Protectli device 
    * Initial configuration and customization
2. **Implementation Testing**
    * Live notes and findings from my experimentation with the software in the [test environment](https://github.com/micahgrinnell/CCC-410ITS/wiki/Network-Architecture-Design)
    * Configuration necessary for my personal environment and services
3. **Scripts, Ansible, and Other Documentation**
    * Collection of scripts and ansible playbooks I've written to assist with configuration 
    * Other config files or notes I think should be included 

_Again, this is an evolving page so everything seen here is subject to change._
## Startup & Configuration 

**In this section will be rough notes of the actions I completed upon startup. These notes will eventually be turned into an easier to digest guide**  
  
Upon initial boot, pfSense was already installed so I decided to make it the first software for testing. In the future information for pfSense installation will be added. Below, I will list my first steps for the first configurations:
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
  
## Implementation Testing
  
## Scripts for Installation and Configuration
