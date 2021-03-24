## How to install Untangle
This page will briefly guide you on how to download and install Untangle onto your Protectli networking device. The process may vary from case to case depending on the software version, devices being used, and resources available. In this example, the tools at my disposal are:
* 16GB USB drive
* 4 Port Protectli Device 
* Internet connection
* Personal computer
### Process 
1. Download the latest Untangle ISO from their [website](https://www.untangle.com/untangle-ng-firewall/free-trial/).  
2. Download, install and run [Rufus](https://rufus.ie/en_IE.html)
   * Select USB drive under 'Device'
   * Select Untangle ISO file under 'Boot selection'
   * Click start
4. Once complete insert the USB drive into a networking device
5. Boot from the USB drive and let Untangle boot into the installer wizard
6. Follow the defaults of the wizard and reboot 
7. Once booted to the pfSense option menu, select a guide below:
   * [[Manual Untangle Configuration]]
   * [[Scripting with Untangle]]