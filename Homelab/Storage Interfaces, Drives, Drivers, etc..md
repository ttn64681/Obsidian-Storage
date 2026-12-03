```table-of-contents
```
# Intro
- There are 4 parts of every storage drive:
	1. The Physical Shape (Drive)
	2. The Data Highway (Bus)
		1. physical wires / copper traces connected to motherboard carrying electricity
	3. The Protocol
	4. The Software Driver (Translator)

![[Storage Interfaces, Drives, Drivers, etc.-2.png]]
## SATA & NVMe
- SATA and PATA and NVMe are different styles of <span style="background:#fff88f">HOW storage is connected in your PC.</span>

- Timeline:
	- Parallel Advanced Technology Attachment (PATA)
	- IDE
	- Serial Advanced Technology Attachment (SATA)
		- have 2 plastic notches built into the drive, where 2 separate internal cables inside PC connect to (one from motherboard, one from PC's PowerSupplyUnit)
	- PCIe +NVMe

![[Storage Interfaces, Drives, Drivers, etc..png]]

| Layer                    | PATA | IDE | Standard SATA SSD                                               | Modern NVMe SSD                                                         |
| ------------------------ | ---- | --- | --------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 1. Physical Shape / Plug |      |     | 2.5, 3.5 inch flat rectangle, slot                              | M.2 gum-stick or U.2, gum-stick slot                                    |
| 2. Bus                   |      |     | SATA data + power cables                                        | PCIe motherboard lanes (point2point duplex lanes closer to motherboard) |
| 3. Protocol              |      |     | SATA for physical connection, AHCI for organizing data requests | NVMe for organizing data requests                                       |
| 4. Driver                |      |     | Standard AHCI Driver                                            | Standard NVMe Driver                                                    |
![[Storage Interfaces, Drives, Drivers, etc.-1.png]]

- SATA vs NVMe
	- SATA defines the physical drive, cables, and the bus rules
	- NVMe defines the physical drive, and the bus rules... no cables or connection.
		- NVMe is just a super fast software protocol/language that borrows existing hardware: 
			- uses a physical M.2/U.2 shape to plug directly your motherboard's **PCIe** data highway ***directly*** *(the same high-speed slots used by graphics cards)*

# Takeaways


- You have HDDs vs SDDs (both may colloquially be known as "hard" drives)
	- HDDs: cheaper per gigabyte, offering huge storage sizes, but slower/noisier since uses magnetism, spindle, platter...
	- SDDs: faster and more durable with no moving parts but more expensive

- HDD -> SATA HDD
	- Large backups, media libraries, long-term bulk storage on budget
- SDD -> NVMe (M.2/U.2) sticks
	- OS location (although sent to kernel-level RAM), everyday apps location (Chrome, Spotify, Word), video games, and active video or photo editing
		- (everything is relocated into RAM for speed/smoothness)

