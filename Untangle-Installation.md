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
5. Boot from the USB drive and let Untangle boot 
   * Once the menu appears, select Graphical Install
   * Select language and keyboard language
   * Select timezone
   * Choose the main disk to partition and install
   * Wait for the installation to complete
6. Follow the setup wizard
   * Set admin password and email 
   * Choose install type (I chose Student) and Timezone
   * Verify NICs are mapped to the desired interface
   * Configure IP address depending on your individual circumstance (I used DHCP)
   * Keep 'Router' option selected and change any networking information as needed (I left everything as default)
   * Ensure 'Automatically Install Upgrades' is selected and press Finish
   * Press 'Go to Dashboard'
7. : From here, decide which configuration guide you would like to follow: 
   * [[Untangle Configuration Using GUI]]
   * [[Untangle Configuration Using Scripts]]