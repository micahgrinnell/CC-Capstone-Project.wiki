![opnsense](https://user-images.githubusercontent.com/47792060/100757674-a7fa5080-33bc-11eb-8692-64c570840b48.jpg)

## Startup & Configuration
**In this section will be rough notes of the actions I completed throughout testing. These notes will eventually be turned into an easier to digest guide**  

Since pfSense was already installed on the device, this is the first OS I installed directly onto the device. Below I will outline my process.
1. Download OPNsense image from (https://opnsense.org/download/)[https://opnsense.org/download/]
    * amd64
    * vga image type
    * NYC*BUG Mirror Location
2. Write image to USB drive
    * Download Rufus from (https://rufus.ie/)[https://rufus.ie/]
    * Transfer image using Rufus to USB drive
3. Install OPNsense
    * Boot device to BIOS
    * Boot from USB drive
    * Wait for install to complete
4. Login and change password
    * User: root
    * Pass: opnsense
5. Connect PC to LAN
6. Navigate to 192.168.1.1 and login with the your new credentials 
7. Do initial configuration
    * System > Wizard
    * Hostname: fw-OPNsense
    * Primary DNS: 8.8.8.8
    * Defaults for the rest and next page
    * Upstream Gateway: 10.0.0.1
    * Uncheck "Block RFC1918 Private Networks"
    * LAN IP Address: 192.168.1.1
    * Subnet Mask: 24
8. Add a WAN firewall rule
    * For now, all the defaults work for us
    * Save
9. Set NAT forwarding rule 
    * Firewall > NAT > Outbound
    * Select Hybrid outbound NAT rule generation and click save
    * Then click add in the top right
    * Interface: WAN
    * TCP/IP Version: IPv4
    * Protocol: any
    * Source address: LAN net 
    * Source port: any
    * Translation/target: Interface address
    * Save
10. Save and upload config file to Github

    
_I found this documentation on the Protectli site at (https://protectli.com/kb/how-to-install-opnsense-on-the-vault/)[https://protectli.com/kb/how-to-install-opnsense-on-the-vault/]_
