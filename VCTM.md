***

### Introduction ###
The most relevant publication about multicast support in Virtual Channel routers for on-chip environments can be found [here](http://projects.csail.mit.edu/wiki/pub/LSPgroup/PublicationList/multicast.pdf). This router reduces the number of bits required to encode multicast information, assignating an ID to each different set of destinations and storing this information at each router rather than at message header. TOPAZ provides most of its routers with multicast support, including all [Virtual Channel Router](VirtualChannel) implementations. This way we are able to mimic the behavior of VCTM router with unlimited storage capacity for *destination sets*. Therefore, what we call VCTM router is merely a Virtual Channel Router with classical multicast support through DOR trees. This can be seen as an idealized VCTM router without setup phase and with unlimited storage for destiantion sets information".

***

### Details ###
The way to simulate the idealized version of VCTM is to pick your Virtual Channel router configuration and choose the appropriate injector: WH-MCAST (the one which does not convert one multicast message into multiple unicast ones).
