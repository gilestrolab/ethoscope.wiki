This page is intended for system maintainers. 
It will describe:

* How to set up a node(#node)
* [How to set up the wireless network](#net)
* The services run by the node, and how to start/stop them
* How to access/backup the experimental data

Other pages explain how to [set up an ethoscope](Builders) and [contribute to development](Developer).

You are also expected to have already read the [experimenter documentation](Experimenters)

# Set up the node<a name="node"></a>

# Set up a wireless Network<a name="net"></a>

This section describes one way to set up the network. You are expected to customise this a bit depending on your specific context.

## Router

The idea is to connect many devices and a unique node to a single wireless network.
In order to do that, we can work with a router. In our lab, we have used a TP-LINK router to connect up to 30 devices. Then you may want to add a professional access point to control more devices (e.g. [unifi AP](https://www.ubnt.com/unifi/unifi-ap-ac-lite/))

## Configuration

Here, we will give a default configuration that matches the rest of the installation instruction (e.g. network names/credential). 
If you know what you are doing, you can of course change these. This can be helpful if say you wanted to have several networks in the same room.

### Wireless configuration 

* Set the **name of the network** to `ETHOSCOPE_WIFI`
* The default **password** is `ETHOSCOPE_1234`
* Ensure you use 2.4GHz (5GHz may not work with all pi dongles/wifi cards)

### DHCP

* **start ip** is `192.169.123.6` (we reserve the first IPs for possible static IP nodes)
* **end ip** is `192.169.123.250`
* **default gateway** is `192.169.123.254`

A **very important thing** is to reserve the ip `192.169.123.1` to the node.
in order to do that, you will need the MAC ip of the **wireless interface** of the node.
**DO NOT PUT THE MAC IP OF THE ETHERNET INTERFACE**

In order to get it, you can use `ip link` on the node. You will get something like:

```sh
$ ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 10:bf:48:ba:d3:84 brd ff:ff:ff:ff:ff:ff
3: wlp5s1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DORMANT group default qlen 1000
    link/ether 00:26:5a:e6:47:f1 brd ff:ff:ff:ff:ff:ff
```

In this example, my wireless interface is `wlp5s1` (all wifi interfaces start with `wl`), then my MAC address is `00:26:5a:e6:47:f1`

As long as you know what you are doing, **you can also use a second ethernet card**, instead of a a wireless connection to connect to the intranet. This will make scanning and backups faster.

