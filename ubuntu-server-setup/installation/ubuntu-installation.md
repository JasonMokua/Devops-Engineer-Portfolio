# Ubuntu Installation

#### Keyboard Layout
This section asks you to select the keyboard layout. Misconfiguring this is like speaking English and Ubuntu interpreting as if you're speaking French. When you press the key labled "G",You want Ubuntu to register it as the "G", not a different character.

#### Installation Type
I choose the default Ubuntu server because it comes with pre-installed commands.

#### Network Connections
VirtualBox assigns the virtual machine a virtual network card and the VirtualBox DHCP system assigns your virtual machine a IP4v address. 

##### Step By Step Process Of VirtualBox NAT Networking System works
When you run ```curl random_url.com```, you computer first needs to resolve the domain name into an IP address. It does this by sending a query to the configured DNS server.
Once the IP address has been fetched,  the curl application makes a request to Ubuntu and Ubuntu network stack starts to create packets that includes the data and network headers and also decides which
network interface the packets well be sent to.

The packets are then sent to the network interface card, which in this case is enp0s3. The virtual network card interface tax queue (TX) holds the packets waiting to be transmitted. The Linux network drive notifies the virtual network card interface that the packets are ready to be sent. The virtual network card sends the packets to VirtualBox's networking system. 

Since I'm using a NAT networking mode, the source IP address ( virtual machine's private address ) of the packets is switched to the host's IP address and VirtualBox's networking system keeps track of this by keeping a translation table. VirtualBox then forwards the packets from the host IP computer to the specified destination.

The server sends back to response and VirtualBox uses its translation table to determine which virtual machine the response belongs to.Once the packets reach the virtual machine, Ubuntus networking stack breaks down the packets and sends the data back to application, in this case curl. 

#### Proxy Server
A proxy server is a intermediary that sits between your computer and the internet. I have left this blank as I did not need to use this feature.

#### Mirror 
A Mirror is a server that stores packages. When you use apt to download, you are downloading from a mirror.

#### Guided Storage Configuration
Guided storage section is about how you want your storage arranged. 
I choose this option because you can easily increase or decrease the logical volume without changing the disk. 
A logical volume is a part of a pool of storage.
A volume group is a pool of storage.
A physical volume can be a physical disk or a virtual disk or one partition.
An dynamically allocated virtual disk is a disk that grows as data is added to it until it reaches its set limit.








