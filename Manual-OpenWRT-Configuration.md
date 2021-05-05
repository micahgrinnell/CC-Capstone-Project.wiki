## Overview
On this page, I will be demonstrating how to use the OpenWrt web GUI to configure basic hardening settings and install additional packages. For those with little command line or technical experience, I reccomend using the web interface due to it's simplicity. Everything is laid out in easy to understand sections with descriptions of each setting. The extensive and detailed documentation can also be found on the [OpenWrt website](https://openwrt.org/docs/guide-user/luci/start).   
   
This 'guide' will be split into two sections, changes I highly recommend doing, and some that are suggested but can be quite useful. All of these changes are optional, but they will make your networking QoL higher and increase security greatly. A few of the additional packages are more for fun and depend on the hardware you have available.   
   
### **When you first login to the web interface you will be met with the dashboard page:**
![dashboard](https://user-images.githubusercontent.com/47792060/117171981-5efa5e00-ad99-11eb-9bd2-cf18710fb5d8.PNG)

## Recommended Hardening and QoL Changes
* [[System]] 
* [[Network Changes]]
* Change LAN static address from default
* Change DHCP and DNS files
* Change DNS server port
* [Set basic firewall zone settings](https://openwrt.org/docs/guide-user/firewall/fw3_configurations/fw3_config_examples)
* Backup and save file

### Suggested Packages
* [Adblock](https://openwrt.org/docs/guide-user/services/ad-blocking)
* [Reduce latency/lag](https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm)
* [Wireguard Server](https://openwrt.org/docs/guide-user/services/vpn/wireguard/server)
* [Wireguard Client](https://openwrt.org/docs/guide-user/services/vpn/wireguard/client)
* [DNS Encryption](https://openwrt.org/docs/guide-user/services/dns/start#encryption)
* [Tor Client](https://openwrt.org/docs/guide-user/services/vpn/wireguard/client)
* [Home Automation](https://openwrt.org/docs/guide-user/services/automation/domoticz)
* [BCP38](https://openwrt.org/packages/pkgdata/bcp38)
* [Weather station](https://openwrt.org/docs/guide-user/services/automation/pywws)
* [Banip](https://openwrt.org/packages/pkgdata/banip)
* [DNS Recursion](https://openwrt.org/packages/pkgdata/luci-app-unbound)


The default configuration accepts all LAN traffic, but blocks all incoming WAN traffic on ports not currently used for connections or NAT.