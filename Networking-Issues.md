Sometimes music networks have problems with incomplete Peer detection. Some users are not visible, or only see a few other users.

A couple of things which may be related:

* In general seems preferable to only have a connection on the relevant interface. Having wifi active when connected by ethernet can cause problems, and vice versa. One issue is that it seems that while SC seems to receive all incoming messages for its port, it only broadcasts on the 'primary' one. Utopia makes use of broadcast messages for some purposes, so this can mean that some Peers are seen, but do not see others. This behaviour may vary subtly depending on platform.
* Cross-platform use of Mac created ad-hoc wifi networks is not reliable. We started using a TP-Link battery powered router with BEER (Rainer put us on to it) and it's been very solid.
* I think in some cases machines may not be configured to accept broadcast messages or (more likely) run into problems because of subnet mask issues.

* Possible solutions: 
    * If possible, bring your own well-configured portable wifi router. 
    * Make a dedicated network music setup, and switch to that for performances.
        * E.g. on OSX: 
Go to System Preferences -> Network, and make a new setup called NetMusic. Delete Ethernet, Bluetooth, FireWire, leaving WiFi as the only available connection. Go to "Advanced", and in the WiFi panel, check that your preferred WiFi network is on top of the list. In the TCP/IP panel, set Configure IPv4 to DHCP, and Configure IPv6 to automatic. 
    * If you use a dedicated wifi router, you can also choose a fixed IP number for every participant, and use those.

-------
A similar issue seems to involve connection problems. In a two person setup, it manifests like this: 
Peer 1 will see himself and Peer 2, who will see only herself. Peer 1 will get the following error:

```
caught exception in primitive NetAddr:sendMsg
ERROR: send_to: No route to hostERROR: Primitive '_NetAddr_SendMsg' failed.
Failed.
```

We experience this in BEER sometimes using our battery powered TP-Link router. I'm not sure if it happens with ad hoc wireless networks. We solved it by Peer 2 going into network preferences and selecting 'renew DHCP lease'. This seemed to sort out the connection issues. Not sure why it happened initially.

-------

In general we have found hard configured setups (with manually configured addresses, etc.) using a switch to be the most reliable.

-------

Apparently you can set service order in network preferences on OSX, so prioritise wifi or ethernet. I haven't tested, but this may help. 

-------

Occasionally you may get endless streams of ```Peer Name rejoined the Utopia```. (We saw this recently with a Windows machine.) This seems to be caused by multiple sclang instances sending the same hail from different ports ('zombie' sclangs seem possible, at least on Windows). Quitting them from Task Manager (or equivalent) solves it.