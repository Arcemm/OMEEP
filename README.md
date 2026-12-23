# OMEEP - Open Modular Embedded Electronic Project 🧩
###### or any other name if anyone's got a cooler idea but I think this logo already shows that it's pretty cool 🤙 ...
<img width="789" height="443" alt="super_logo_noalpha_2" src="https://github.com/user-attachments/assets/e4a67515-9d3f-4374-b151-4eae3670ca0c" />

## As of now ?
I'm working on the BMS, as it's a hang-up on a lot of other personal projects.

# Presentation
A project that aims to provide open, reusable hardware and software building blocks for embedded electronic projects.

PCBs are becoming less and less expensive (assuming the ia boom doesn't price hike that as well) and even PCBAs are 
increasingly considered for use by hobbyists through the famous new broad-public manufacturers.

In here I want to collect a library of blocks (schematics, capabilities, software and even PCB placement 
documentation) for anyone to use under the very cool **"mystery" license(s)** (haven't decided on the licenses yet if anyone's got any preferences)

# Warning ⚠️
***Wee woo wee woo*** --- everything you're about to read is heavily work-in-progress or
even just a ping on the whiteboard.
Though if you 🫵've got anything to say or add feel free to create an issue.

# Demonstrator
For now, the project's objective is to produce enough building blocks (let's call them MEEBIES 🧩!) to make 
a portable music player (PMP) as a demonstrator of a finished embedded system.
[cool concept drawing]

Its intended features are not fully fleshed out but it would look something like this :
### 🟦 <ins> hardware blocks (or meebies) features (to serve as proof of concept) </ins>:
- a 3.5 mm TRRS (CTIA) headphone jack with a high-resolution DAC
- Bluetooth 5.2+ with high-res audio codecs such as LDAC, LHDC or aptX HD, depending on the chip used in the end
- Wifi: ideally Wi-Fi 6 or newer, WPA3-Personal (WPA2 compatible)
- Color OLED screen, maybe eInk if high refresh-rate and/or colored ones continue to become more affordable.
- USB-C: Power Delivery, dual-role data and power (DRD/DRP), USB Audio Class 2.0
- SD card slot
- Internal storage : eMMC or SPI NAND
- integrated BMS : 1S lithium battery support to start with
- haptic : linear resonant actuator (LRA)
- volume control : pressure sensitive slide bar
- use of a SoM like the Milk-V Duo Module 01 (other SoM are considered) <img width="80" height="80" alt="duo module 01" src="https://milkv.io/duom01/size-view.webp" />
- (if i manage to do it, a way to "click-on" extensions. They could be for exemple a different DAC with a jack 4.4 or 6.35mm or other peripherals)


### 🔴 <ins> software objective </ins>:
##### _SoM :_
- Buildroot linux for the SoM
- device tree
- necessary hardware drivers and documentation
##### _ICs :_
- firmware
- documentation
##### _Software :_
- OpenSubsonic client support
- DSP settings based on used listening device

Until I choose the final open license(s), the repo is all rights reserved.
