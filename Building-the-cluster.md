# Introduction
The cluster itself is composed of 8 Raspberry Pi 4 Model B nodes, with an additional Raspberry Pi 4 Model B that serves as a login node but does not perform any computation. The cluster consists of two racks, each sustaining four Raspberry Pis, all equipped with CPU fans and heat sinks for different components in order to prevent overheating of the cluster.

<div class="row">
  <div class="column">
    <img src="https://github.com/pedrojalles/gaudi/blob/master/.images/halfrack.JPG"
     alt="Half Rack"
     width="200px"
     height="200px"
     style="float: left; margin-right: 10px;" />
  </div>
  <div class="column">
    <img src="https://github.com/pedrojalles/gaudi/blob/master/.images/halfrack.JPG"
     alt="Half Rack"
     width="200px"
     height="200px"
     style="float: left; margin-right: 10px;" />
  </div>
</div> 





At the center of the system is a 16 port Gigabit switch (TL-SG1016D) allowing to connect all of the nodes and make use of their Gigabit Ethernet ports.

