# Research Hub
Below will be the compilation of all the research I have completed on white-box switching, its financial and technical benefits, and other data. Each header is a separate reference with a corresponding link.

## [Bare Metal Networking - Leveraging "White Box" Thinking (2014)](https://www.pica8.com/wp-content/uploads/pica-whitepaper-white-box.pdf)
 
This is a relatively older source, originating from PICA8, a prominent NOS development organization. 

### Important Findings
* White Boxes are becoming much more popular 
  * [InfoWorld](https://www.infoworld.com/article/2609937/the-rise-of-white-box-switches.html) authors predicted a "sizeable uptick in white box sales over the next five years" (2015-2020)
  * Former Cisco CEO John Chambers said white boxes are a threat to the company's margins
* ODMs (Original Device Manufacturers) sell switches to OEMs (Original Equipment Manufacturers, Cisco, Juniper, etc.) who then load their own operating systems onto the devices and sell the final products as bundles. 
* Due to the switch software being closed and proprietary, making any changes to the network ecosystem is extremely costly 
* PICA8 offers both their open-source operating system (PicOS) and preloaded switches as products
   * Those who want to use different hardware with PICA8's customizable software can
   * As well as those who just want customizable software already installed on the switch
* Compatability between bare-metal devices and PICA8
   * There are three requirements for the device to be portable with PicOS: the CPU Board Support Package (BSP), the "U-Boot", and the ASIC's APIs.
   * "This is why all the shite box, software-defined networking vendors either sell the complete switch and OS solution or provide a list of pre-qualified devices so you can directly buy the hardware."

## [Pica8 White box switching fundamentals](https://www.youtube.com/watch?v=2bOX1jlpV8k)
 
This short video gives a basic fundamental overview of what white-box switching is and what its capabilities are. 

### Important Findings
* Pica8 allows one to run a Linux based operating system in 2 different formats
  * Layer 2/3 switch using BGP and OSPF
  * Open vSwitch with open flow controllers
* There is no reason to be running a proprietary operating system when you can use the more customizable Linux OS's and bash shell.

## [Myth-busting: White-box Switches are No Bargain](https://blogs.cisco.com/news/myth-busting-white-box-switches-are-no-bargain)

A conflicting view on White Boxes from Cisco bashing it's "hidden costs"

### Important Findings
* Two independent reports highlight how the up-front cost savings of white box switches are small when compared to traditional vendors
  * "Whitebox Switches are Not Exactly a Bargain" Deutsche Bank (No article found)
  * ["The Myth of White-Box Network Switches" Forrester](https://www.forrester.com/report/The+Myth+Of+WhiteBox+Network+Switches/-/E-RES118267)
* "Cisco analysis shows that white-box switches are more expensive when you include operational expenditures, such as integration of third-party software, tools and support costs"
* Overall this seems like a Cisco ploy in order to steer people away from white boxes 
  * They want people to purchase their products so they will say that their competition is more expensive. 

