```table-of-contents
```
# Overview
- Why do you need an OS?
	- the link b/w the apps running and the hardware
	- controls interaction b/w components:
		- memory, hard drives, i/o devices like keyboard, CPU
- your apps also uses your specific OS
	- that app was *specifically written* to run in that OS
- humans need a way to interact w/ the machine
	- OS allows computer to process human input and provide an output

- **Standard OS features include:**
	- *File Management:* add, delete, rename
	- *App Support:* mem management, swap file management
	- *Input/Output support:* printers, keyboards, storage drives, USB drives
	- *OS config and management tools* to keep OS running efficiently

## Linux
- free, open-source
- Unix-compatible software system (unix-like, but not Unix)
- many diff distributions
- works on wide variety of hardware
![[Operating Systems.png]]
## Apple macOS
- Desktop OS running on Apple hardware *exclusively*
- easy to use, extremely compatible, relatively fewer security concerns
- less industry support, higher initial hardware cost
## Chrome OS
- Google's OS based on Linux kernel
- Centers around Chrome web browser
	- most apps are web-based
- Many diff manufacturers, relatively less expensive
- Relies on cloud, connect to Internet
## Apple iPadOS
- Operating system for Apple's iPad tablets
	- a variant of Apple's phone iOS
- Tablet features
	- Desktop browser (Safari)
	- Second monitor (Sidecar)
	- Keyboard support
	- Multitasking
## Apple iOS
- Apple iPhones
	- Based on Unix
	- Closed-source - no access to source code
	- Exclusive to Apple products
- iOS Apps
	- Apps are developed w/ Apple's SDK on macOS
	- Apps must be approved by Apple before release
	- Apps are available to users in the Apple App Store
## Google Android
- maintained by a consortium of companies known as: Open Handset Alliance
	- Open-source OS, based on Linux
	- Supported on many diff manufacturer's devices (unlike Apple)
- Android Apps
	- Apps are developed on Windows, macOS, and Linux w/ the Android SDK
- Apps available from Google Play
- Apps are also available from third-party sites (i.e., Amazon Appstore)
## Vendor-specific limitations
- End-of-Life
	- Diff companies set their own EOL policies
- Updating
	- iOS, Android, and Windows check and prompt for updates
	- Chrome OS will update automatically
- Compatibility b/w OS
	- Some movies and music can be shared
- Almost no direct app compatibility
	- Fortunately, many apps have been built to run on diff OSes
	- Some data files can be moved across systems
	- Web-based apps have potential (OS agnostic)
# OS Kernel
- Kernel is the <span style="background:#fff88f">core piece of software inside OS</span>
- acts as invisible bridge b/w software apps and the physical hardware (CPU, RAM, hard drives)
	- the manager of all the hardware

- <font color="#ffff00">Kernel manages:</font>
	- CPU Management (Process Scheduling)
		- decides **which** apps or programs get to use CPU and **when**, allowing multi-processing
	- RAM Management (Memory Management)
		- **assign blocks of RAM** to active programs w/o stealing other's or overwriting
	- Enforcing Permissions (System Caller Privileges):
		- on system call -> "is this app allowed to read or write to this protected memory addr or system file?"
	- Storage and Device Management (Drivers)
		- kernel manages and communicates w/ device's **drivers** that lets software control hardware (hard drives, SSDs, mice, keyboard, wifi cards)... *save files, type commands, etc.*
- <font color="#ffc000">Kernel ensures efficient multitasking and system stability</font>


- Kernel **stored** in diff places depending on *OS* and *hardware*. Although always, in some permanent storage when computer off, and copied into RAM in restricted **kernel space*** when computer on.

| OS            | Kernel Type | Typical File Loc on Disk                                                                                     |
| ------------- | ----------- | ------------------------------------------------------------------------------------------------------------ |
| Windows       | Windows NT  | C:\Windows\System32\ntoskrnl.exe                                                                             |
| Linux         | Linux       | /boot/vmlinuz (often followed by version#)                                                                   |
| macOS         | XNU         | (Historically: /System/Library/Kernels/kernel) often under /System/Volumes/Preboot/... or managed via kmutil |
| Android / iOS | Linux / XNU | Stored in a dedicated, read-only `boot` partition on internal flash memory                                   |
- Even on the *same OS, the underlying kernel file is different for different chip designs*.

| Hardware                                | Difference                                                                                                                                                            |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PC                                      | Desktops and laptops store kernel inside standard file system folder (i.e. /boot or System32) on an SSD.                                                              |
| Smartphones                             | Smartphones and tablets typically flash the kernel image directly onto a hidden, locked partition on embedded storage so users and apps cannot accidentally alter it. |
| ARM processor (Silicon Mac, Smartphone) | Requires a kernel compiled specifically for ARM instructions                                                                                                          |
| x86_64 PC (Intel, AMD)                  | Uses a kernel built for x86 architecture.                                                                                                                             |
## Kernel vs User Mode
![[Kernel vs User Mode.png]]
## Driver
- <font color="#ffff00">specialized software programs</font> that act as **translators b/w** *OS's kernel* and *physical devices*
	- <font color="#7f7f7f">translated general OS or kernel commands into device-specific instructions so hardware like printers, graphics cards, or network adapters can work</font>
- they reside on your computer's main hard drive,<font color="#ffff00"> inside the OS</font>
	- can be installed, updated, and deleted
	- *Types of Drivers in regards to how they are loaded into RAM:*
		- **Static:**
			- are compiled/combined directly with the main kernel file
		- **Loadable Modules** (Dynamic):
			- separate from main kernel file
			- are loaded into kernel's into private kernel memory when needed (device plugs in)
			- once loaded, operates w/ kernel privileges
		- **User-Mode:**
			- separate and run outside of kernel space

- essentially:
	- <span style="background:#fff88f">the software that allows the OS to talk to the physical hardware devices</span>
	- the Driver is often considered an extension of the kernel itself

- Flow:
	- `OS command -> Driver Stack -> Physical Hardware`
	- e.g. Spotify app asks kernel to play sound:
		- Kernel calls Audio Driver in "Driver Stack (list of Drivers)"
		- Audio Driver tells audio chip to vibrate your speakers

- *Types of Drivers in regards to what hardware they support*
- **Generic Class Drivers:** *Basic Hardware*
	- built into OS ahead of time:
		- e.g. Microsoft, Apple, Linux pre-install generic "USB HID (Human Interface Device) Driver" into Windows, MacOS, and Linux
- **Class/Port** and **Minidriver/Miniport pair:** *Specialized/Custom Hardware*
	- class/port -> handles mostcommon OS stuff
	- minidriver/miniport -> proprietary/complex/custom, handles specific stuff
		- e.g. NVIDIA chips, custom RGB lighting...

```
[ App Software ] 
	│ (e.g., Spotify wants to play audio) 
	▼ 
[ Operating System API / Subsystems ] 
	│ (Translates app request into system commands) 
	▼ 
[ OS Kernel ] 
	│ (Manages permissions, memory security, and scheduling) 
	▼ 
[ Device Driver ] <--- This is the essential translation layer! 
	│ (Translates kernel commands into specific hardware binary/registers) 
	▼ 
[ Physical Hardware ] (The actual chip, wires, or antennas)
```

- NOTE: Operates on Layer-2 of IP Stack:
	- responsible for framing datagrams:
		- encapsulate IP packets into Ethernet Frames
		- append MAC src and dest addresses
		- handle error checking
