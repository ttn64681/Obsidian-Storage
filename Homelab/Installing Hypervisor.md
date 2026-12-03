```table-of-contents
```
# Hypervisor
- system to create VM's by allocating resources from baremetal host
- acts as an Operating System by itself
	- comes with Linux usually, like Debian if Proxmox
## VM's
- each has its own:
	- **virtual IP (VIP)**
		- <font color="#ffff00">gotten either through DHCP, or if not connected to router/DHCP server, temp local-link IP </font>
	- **virtual MAC Address**
	- since each VM has its own isolated OS:
		- **OS** handles defining the **port range** ($2^{16}$) of TCP and UDP ports
# Installing Hypervisor
## ISO file
- download hypervisor (like Proxmox) **ISO** onto flashdrive
	- ISO - International Organization for Standardization
	- **.iso** -> **ISO 9660 file system standard**
		- standard that made so any computer, regardless of OS, can read data on a CD=ROM

- .iso:
	- a digital clone of a physical setup disc
	- you download this and 

- Proxmox is built on top of Debian Linux
	- Linux is open-source, monolithic, and allows Proxmox to efficiently split up hardware for virt

## QEMU
- "quick emulator": (**virtual hardware)**
	- by itself, it simulates hardware entirely in software
		- e.g. simulate an ARM processor on an Intel chip
	- however, purely software emulation is very slow

## KVM
- "Kernel-based virtual machine": ()
	- feature built directly onto Linux kernel
	- Turns host OS into "Hypervisor"
	- "Run unmodified virtual server - Linux or Windows"
	- Allows guest VMs to talk directly to physical AMD or Intel CPU



# Steps
- install onto flashdrive via Rufus to make it bootable when plugged in
	- Proxmox iso version may be "hybrid," meaning it creates 2 volumes in the usb's storage partition
		- volume (1): the legacy booting files
		- volume (2): the modern UEFI files

- if you get "No support for hardware-accelerated KVM virtualization"
	- will have to enable in BIOS settings
		- HP computer brand -> `[F10]` key
		- 

## Management Network Configuration
- Management Interface
	- **`nic0`** - *physical Ethernet port* on back of hardware
		- **NIC** card can manage multiple nic ports
			- (a wireless NIC adapter would be called `wlan` or `wlp2s0` or `Wi-Fi` )
	- **`ac:16:xx:xx:xx:xx`** - *MAC addr* burned into NIC (on permanent flash memory containing MAC + firmware)
	- **`e1000e`** - name of Linux kernel driver that manages the nic0 ethernet port
		- (wireless kernel driver would be called `iwlwifi` or `rtw88` or `b43`)

- Hostname (FQDN)
	- pve-node1.local
- IP Address (CIDR)
	- 10.0.0.200/24
- Gateway
	- 10.0.0.1
- DNS Server
	- 75.75.75.75