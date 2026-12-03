```table-of-contents
```
# Intro - BIOS and UEFI
- Basic Input/Output System
- The software used to start your computer (even w/o OS)
- called many things (all pointing to the same thing):
	- the firmware
	- System BIOS, ROM BIOS
	- ROM or flash mem

- **What BIOS does on startup**:
	1. Checks for and Initializes CPU and memory
		- Build the workspace
	2. POST (Power-On Self-Test)
		- a basic hardware test
		- will show a prompt if a test is failed
	3. Look for a boot loader to hand off to OS
		- Starts/loads the OS

- **BIOS software location**:
	- lives somewhere in **motherboard** (check motherboard manual)
	- "BIOS chip" 

- 2 types of BIOS:
	- **Legacy BIOS**
		![[BIOS.png]]
		- the OG (>25 yrs)
		- instead of accessing hardware directly, older OSs talked to hardware thru the BIOS
		- limited hardware support
			- **no drivers** for modern network, video, and storage devices
			- *(doesn't know a NiC is connected, meaning you can't browse Internet)*
	- **UEFI BIOS**
		![[UEFI.png]]
		- Unified Extensible Firmware Interface
			- Based on a standard from Intel called EFI
		- <font color="#ffff00">UEFI is a defined standard/specification</font>
			- implemented by the manufacturers who follow this UEFI standard
			- though, colloquially refers to the actual firmware runnong on a motherboard
			- designed to replace legacy BIOS
			- need a modern BIOS for modern computers

- UEFI advantages:
	- boot from large (>2.2 TB) (storage systems) GUID partition table (GPT) disks
		- also supports FAT and removable media
	- Includes a pre-boot environment
		- this isn't an OS
		- great for troubleshooting before OS has loaded
		- has its own shell, drivers, and apps
			- use CLI to transfer files (backup storage drive), browse Internet
			- usually has remote diagnostics so you can remotely connect to the UEFI BIOS to see whats going on w/o additional software/OS

## Nonvolatile BIOS memory
- Store the BIOS configuration
	- your settings
- Complementary metal-oxide semiconductor **(CMOS)**
	- a type of mem
	- may be backed up w/ a battery
	- needed a power source to remember settings
	- needed a "CMOS" battery
		![[CMOS.png]]
- Noways, **flash memory** *(yet still referred to as CMOS sometimes)*
	- easily stored and accessed
	- today, the CMOS battery may be found on modern motherboards purely to maintain date/time
	- A bad battery will require a BIOS config on every boot

# BIOS Config
- RAM
	- View and configure mem settings
- Hard drive / SSD
	- drive settings
- Optical drive
	- enable/disable
- CPU
	- CPU types

- How is hardware of system performing?
- Is the memory working the way we expect?
- Is the CPU responding properly?

- **Tips:**
	- have backup of BIOS config
		- make notes
		- take a pic
	- Don't make a change unless you're certain of the setting
		- It's difficult to leave it alone