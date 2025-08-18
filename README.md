## VirtualBox: 
Oracle VM VirtualBox is a free, open-source virtualization software that lets you run multiple operating systems (VMs) on a single physical machine (the host).
It’s cross-platform, so it works on Windows, Linux, macOS, and Solaris.


### Key Features
- Multiple VM support — run several at once (depends on host resources).
- Snapshots — save VM states and roll back if something breaks.
- Cloning — duplicate a VM quickly.
- Shared Folders — share files between host and guest.
- Disk sharing — multiple VMs can use the same disk (for clustering).
- Clipboard sharing — copy/paste between host and VM.
- USB device passthrough — use USB devices inside the VM.
- Multiple network modes — NAT, Bridged, Host-Only, Internal, etc.
- Virtual hardware — CPU, RAM, storage, audio, display, network cards.


### Networking in VirtualBox:

VirtualBox has **06 main network modes**, and the one you choose decides whether your VMs can talk to each other, to the host, and to the outside world.

#### 1. Host-Only Adapter:
- **VM can communicate only with the host and other VMs on the host-only network.**
- **No internet** unless you add a second adapter (**NAT or Bridged**).
- Good for:
    - Private internal networks between host and VM.
    - Cluster interconnect networks (e.g., RAC private network).


##### Create Host-Only Adapter:

1. Select your VM - click `Settings` - `Network` - select `Adapter 1`:
    - [✔] Enable Network Adapter
    - Attached to: `Host-only Adapter`
    - Name: `VirtualBox Host-Only Ethernet Adapter`

![alt text](./assets/01.png)


![alt text](./assets/02.png)

![alt text](./assets/03.png)



#### 2. Internal Network: 
- **VMs can talk only to other VMs** on the same named internal network.
- **Host cannot connect**, no internet.
- Good for:
    - Fully isolated lab networks.
    - Multi-node cluster interconnects without host interference.


##### Create Internal Network:

1. Select your VM - click `Settings` - `Network` - select `Adapter 2`:
    - [✔] Enable Network Adapter
    - Attached to: `Internal Network`
    - Name: `intnet`

![alt text](./assets/04.png)



#### 3. Bridged Adapter: 
- **VM connects directly to your physical network**.
- Gets an IP from your LAN’s DHCP server (like your real PC).
- Can be accessed by other devices on the network.
- Good for:
    - Making VMs appear as “real” machines on your LAN.
    - RAC clusters, database servers, or web servers you want accessible from outside.


#### 4. NAT (Network Address Translation):
- **Default mode** for new VMs.
- VM gets a private IP from VirtualBox (like **10.0.2.x**).
- Can access the **internet through the host**.
- **Outside systems cannot directly connect to the VM**.
- Good for:
    - Browsing the internet from inside the VM.
    - Isolated VMs that don’t need to be accessed from outside.


#### 5. NAT Network:
- Similar to NAT, but **multiple VMs can communicate with each other on the same NAT network**.
- Still no **direct access from host or LAN** unless you set up port forwarding.
- Good for:
    - Multi-VM labs that need internet access but remain isolated from your real LAN.


##### Create NAT Network:  

1. Go to: `File` - `Preferences` - `Network` - click `+ icon` (Adds New NAT network):

2. Edit selected NAT Network: 
    - [✔] Enable Network
    - Network name: `MyNatNetwork`
    - Network CIDR: `10.0.2.0/24`
    - OK

![alt text](./assets/05.png)

![alt text](./assets/06.png)


3. Select your VM for attach network- click `Settings` - `Network` - select `Adapter 3`:
    - [✔] Enable Network Adapter
    - Attached to: `NAT Network`
    - Name: `MyNatNetwork`

![alt text](./assets/07.png)


#### 6. Generic Driver:
- Advanced mode for special use cases (UDP tunnel, VDE, etc.).
- Rarely needed for normal labs.




### Networking Architecture:


![alt text](./assets/24.virtual-box-net.png)





---
---




### Create Shared Disk:

To share a disk between **two VirtualBox VMs**, you basically need to attach the same virtual disk file to both machines and configure VirtualBox so they can both access it without corrupting data.

#### Create Disk:

1. Select your VM - click `Settings` - `Storage` - `Controller SATA` - click `Adds hard disk`:


![alt text](./assets/08.png)


2. click `Create` Disk:
    - File location: 
    - File size: 10 GB
    - Hard Disk file type:
        - [✔] VDI (VirtualBox Disk Image)
    - Storage on physical hard disk: 
        - [✔] Fixed size 


![alt text](./assets/09.png)


![alt text](./assets/10.png)

![alt text](./assets/11.png)

![alt text](./assets/12.png)

![alt text](./assets/13.png)

![alt text](./assets/14.png)


3. Attache Disk to VM: select your Disk one by one: like `ocr1` - click `Choose` - OK. 

![alt text](./assets/15.png)

![alt text](./assets/16.png)


#### Share the Disk:

1. Go to: `File` - `Virtual Media Manager` - `Hard disks` Tab:  
    - Select the Disk one by one for share: `ocr1`
    - Attributes: 
        - Type: `Shareable` 
    - Apply


![alt text](./assets/17.png)


#### Add Shared Disk to Other VM:

1. Select your Second VM - click `Settings` - `Storage` - `Controller SATA` - click `Adds hard disk`:

![alt text](./assets/18.png)


2. Attache Disk to VM: select your Disk one by one: `ocr1` - click `Choose` - OK. 

![alt text](./assets/19.png)

![alt text](./assets/20.png)

![alt text](./assets/21.png)

![alt text](./assets/22.png)


![alt text](./assets/23.png)





If both VMs will access the disk at the same time, you must use a cluster-aware filesystem (e.g., Oracle ASM, OCFS2, GFS2) to prevent corruption.

