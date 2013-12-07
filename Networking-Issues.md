Sometimes music networks have problems with incomplete Peer detection. Some users are not visible, or only see a few other users.

A couple of things which may be related:

* In general seems preferable to only have a connection on the relevant interface. Having wifi active when connected by ethernet can cause problems, and vice versa. I don't understand the behaviour of SC at a low level (how does it decide which interface(s) to use), and have not tested this cross-platform, but I've found that when only the relevant interface is active, things are much more reliable.
* Cross-platform use of Mac created ad-hoc wifi networks is not reliable. We started using a TP-Link battery powered router with BEER (Rainer put us on to it) and it's been very solid.
* I think in some cases machines may not be configured to accept broadcast messages or (more likely) run into problems because of subnet mask issues.

* Possible solutions: 
- If possible, bring your own well-configured portable wifi router. 
- Make a dedicated network music setup, and switch to that for performances.
- E.g. on OSX: 
Go to System Preferences -> Network, and make a new setup called NetMusic. Delete Ethernet, Bluetooth, FireWire, leaving WiFi as the only available connection. Go to "Advanced", and in the WiFi panel, check that your preferred WiFi network is on top of the list. In the TCP/IP panel, set Configure IPv4 to DHCP, and Configure IPv6 to automatic. 
- If you use a dedicated wifi router, you can also choose a fixed IP number for every participant, and use those.
