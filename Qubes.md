![qubes-logo-icon-name-slogan-fb](https://user-images.githubusercontent.com/47792060/100774519-2a404000-33d0-11eb-9f97-19b076e6f81a.png)

_PSA: This page's content and layout is **temporary**_
## About
QubesOS is another free and open-source networking operating system with a focus on security. It is not exclusivley a networking operating system but can be used on a Protectli device to create a more secure environment.

It ensures security by utilising compartmentalization across the whole system. Related applications and services are placed into isloated _qubes_ where they carry out their designated jobs. These can range from user applications to firewall management. The _qubes_ function as virtual machines, each their own independent system running underneath the QubesOS canopy.
  
For preliminary testing I will be using QubeOS to create firewall and network stack _qubes_. Once implmentation testing begins I will experiment with other services and features QubesOS provides. 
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
  
### Upon installation of Qubes, an error message was recieved: 
![qubes unsupported hardware](https://user-images.githubusercontent.com/47792060/100779610-a5a4f000-33d6-11eb-8f9d-304a29c7c4f6.png)  
**After researching this issue I found that QubesOS can only run on their 6 port devices. Will look more into this.**

1. Download Qubes image from [https://www.qubes-os.org/downloads/](https://www.qubes-os.org/downloads/)
    * Get the latest stable release ISO (at the time of writing this it's 4.0.3)
2. Write image to USB drive
    * Download and use Rufus from [https://rufus.ie/](https://rufus.ie/)
    * Transfer image using Rufus to USB drive
    * Be sure to select DD mode rather than ISO
3. Install Qubes
    * Boot device to BIOS
    * Boot from USB drive
4. Follow installation Wizard
    * Process could not be completed, see the error message above

_I found this information on the Protectli site at [https://protectli.com/kb/qubes/](https://protectli.com/kb/qubes/)
  
## Implementation Testing
  
## Scripts for Installation and Configuration
