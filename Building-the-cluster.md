# Architecture
The cluster itself is composed of 8 Raspberry Pi 4 Model B nodes, with an additional Raspberry Pi 4 Model B that serves as a login node but does not perform any computation. The cluster consists of two racks, each sustaining four Raspberry Pis, all equipped with CPU fans and heat sinks for different components in order to prevent overheating of the cluster.

<br />

Rack assembly          |  Components
:-------------------------:|:-------------------------:
![](https://github.com/pedrojalles/gaudi/blob/master/.images/halfrack.JPG)  |  ![](https://github.com/pedrojalles/gaudi/blob/master/.images/components.jpg)

<br />
<br />


At the center of the system is a 16 port Gigabit switch (TL-SG1016D) allowing to connect all of the nodes and make use of their Gigabit Ethernet ports.

<br />

# Storage
Each of the nodes is equipped with a 32GB MicroSD card for local storage. Adding to this is a 480GB SSD in an enclosure connected by USB to the login node, allowing us to have a parallel file system, suitably named gdifs after our cluster (dubbed from IBM's GPFS).

<br />