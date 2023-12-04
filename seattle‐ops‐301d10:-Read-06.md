### What is the main purpose for implementing NAT on a network?

* The main purpose of NAT is to allow multiple devices in a private network to access the internet through a single public IP address by translating between private and public IP addresses.

### At what layer of the OSI model does NAT happen?

* NAT occurs at layer 3, the network layer, of the OSI model.

### What happens to packets when NAT runs out of addresses in the pool of available IPs?

* When a NAT device runs out of available addresses to assign from its pool of public IPs, any new packets it receives will be dropped and an ICMP host unreachable message sent back.

### What disadvantage does using NAT pose for routers?

* A disadvantage using NAT poses for routers is that they should only operate on layer 3 as network devices but with NAT they have to tamper with layer 4 transport port numbers as well.