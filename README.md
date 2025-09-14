# Opel Crossland X (2018) climatronic panel [STM32G431KB]
The part number is [98221491YX](https://allegro.pl/listing?string=98221491YX). A hack inspired by Wojciech Kochanski from [Systemy Wbudowane](https://www.youtube.com/watch?v=bShfkJVm9cM).

![Opel Crossland X climatronic panel in action](/Assets/Images/opel_crossland_climatronic_in_action.jpg)

> [!NOTE]
> The panel is also a bridge between the LIN bus (sensors?) and the CAN bus - some data from 0x34 is being copied to 0x122. The encoder knob on the LIN slave node breadboard emulates a dimming sensor (just my idea to demonstrate the bridging function) - its pulse count is forwarded by the panel over the CAN bus to the CAN bus node breadboard that emulates some main controller, and then send back by that controller to the panel as backlight brightness command.

# Frames

| ID        | Content                                          |
|:---------:|:------------------------------------------------:|
| CAN 0x350 | buttons (excl. MENU) and knobs                   |
| CAN 0x122 | MENU button, data bridge from LIN bus (sensors?) |
| CAN 0x036 | backlight brightness                             |
| CAN 0x53B | diagnostics(?)                                   |
| LIN 0x31  | diagnostics(?) [sent by the panel]               |
| LIN 0x34  | sensors(?) [asked by the panel]                  |
| LIN 0x39  | ? [asked by the panel]                           |

![Opel Crossland X climatronic panel CAN frames](/Assets/Images/opel_crossland_climatronic_can_frames.JPG)
![Opel Crossland X climatronic panel LIN frames](/Assets/Images/opel_crossland_climatronic_lin_bus_frames.JPG)

# Pinout

| Pin # | Signal   |
|:-----:|:--------:|
| 1     | GND      |
| 2     | LIN bus  |
| 3     | 12 V     |
| 4     | CAN low  |
| 5     | CAN high |
| 6     | NC       |

![Opel Crossland X climatronic panel pinout](/Assets/Images/opel_crossland_climatronic_pinout.jpg)
![Opel Crossland X climatronic panel wiring](/Assets/Images/opel_crossland_climatronic_wiring.jpg)

> [!CAUTION]
> Setting passenger temperature to 15 or more and pressing the MAX (defrost) button generates hard fault in the STM32 CAN-bus node. Area 51 :exploding_head:

# Missing files?
Don't worry :slightly_smiling_face: Just log in to MyST and hit Alt-K to generate /Drivers/CMCIS/ and /Drivers/STM32G4xx_HAL_Driver/ based on the .ioc file. After a couple of seconds your project will be ready for building.

# What's inside?
* [TJA1055T/C Enhanced fault-tolerant CAN transceiver](https://www.nxp.com/part/TJA1055T) (NXP)
* [TJA1027 ISO 17987/LIN 2.x/SAE J2602 transceiver (A27/2)](https://www.nxp.com/docs/en/data-sheet/TJA1027.pdf) (NXP)
* [PCA85162T 4 x 32 I2C-bus Automotive LCD Segment Driver for Low Multiplex Rates](https://www.nxp.com/part/PCA85162T) (NXP)
* [NCV8843 Buck Regulator, 1.5 A, 340 kHz, with Synchronization Capability](https://www.onsemi.com/products/power-management/dc-dc-power-conversion/converters/ncv8843) (onsemi)
* [R5F10PMGL 16-bit mictocontroller](https://www.digikey.pl/en/products/detail/renesas-electronics-corporation/R5F10PMGLFB-X5/13671709) (Renesas)

![Opel Crossland X climatronic panel PCB bottom](/Assets/Images/opel_crossland_climatronic_pcb_bottom.jpg)
![Opel Crossland X climatronic panel switch membrane](/Assets/Images/opel_crossland_climatronic_membrane.jpg)
![Opel Crossland X climatronic panel PCB tom](/Assets/Images/opel_crossland_climatronic_pcb_top.jpg)

# Scanner
* [LIN bus TX scanner [slave node edition]](https://github.com/ufnalski/lin_bus_slave_scanner_g431kb)

# Call for action
Create your own [home laboratory/workshop/garage](http://ufnalski.edu.pl/control_engineering_for_hobbyists/2025_dzien_otwarty_we/Dzien_Otwarty_WE_2025_Control_Engineering_for_Hobbyists.pdf)! Get inspired by [ControllersTech](https://www.youtube.com/@ControllersTech), [DroneBot Workshop](https://www.youtube.com/@Dronebotworkshop), [Andreas Spiess](https://www.youtube.com/@AndreasSpiess), [GreatScott!](https://www.youtube.com/@greatscottlab), [bitluni's lab](https://www.youtube.com/@bitluni), [ElectroBOOM](https://www.youtube.com/@ElectroBOOM), [Phil's Lab](https://www.youtube.com/@PhilsLab), [atomic14](https://www.youtube.com/@atomic14), [That Project](https://www.youtube.com/@ThatProject), [Paul McWhorter](https://www.youtube.com/@paulmcwhorter), [Max Imagination](https://www.youtube.com/@MaxImagination), [Nikodem Bartnik](https://www.youtube.com/@nikodembartnik), [Stuff Made Here](https://www.youtube.com/@StuffMadeHere), [Mario's Ideas](https://www.youtube.com/@marios_ideas), [Aaed Musa](https://www.aaedmusa.com/), and many other professional hobbyists sharing their awesome projects and tutorials! Shout-out/kudos to all of them!

> [!WARNING]
> Human-machine interfaces - do try them at home :exclamation:

200+ challenges to start from: [Control Engineering for Hobbyists at the Warsaw University of Technology](http://ufnalski.edu.pl/control_engineering_for_hobbyists/Control_Engineering_for_Hobbyists_list_of_challenges.pdf).

Stay tuned :sunglasses:
