## How to install pfSense
This page will briefly guide you on how to download and install pfSense onto your networking device. The process may vary from case to case depending on the software version, devices being used, and resources available. In this example, the tools at my disposal are:
* 16GB USB drive
* 4 Port Protectli Device 
* Internet connection
* Personal computer
### Process 
1. Download the latest pfSense image from their [website](https://www.pfsense.org/download/). 
2. Extract pfSense.img from the downloaded folder 
3. Download, install, and run [Rufus](https://rufus.ie/en_IE.html)
   * Select USB drive under 'Device'
   * Select pfSense.img file under 'Boot selection'
   * Click start
4. Once complete insert USB drive into networking device
5. Boot from USB drive and let pfSense boot into the installer wizard
6. Follow the defaults of the wizard and reboot 
7. Once booted to the pfSense option menu, select a guide below:
   * [[Manual pfSense Configuration]]
   * [[Ansible pfSense Configuration]]