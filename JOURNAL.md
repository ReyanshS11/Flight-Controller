---
title: "Flight Controller"
github: ""
description: "A flight controller built for future projects that might need it."
created_at: "2026-10-12"
total_time: "52h 12m"
---

# October 12, 2026: Built Parts List
<!-- fabricate:entry 364 -->

I added in all of the parts needed for this project including researching each of them. I used the helper file to create all of the footprints from EasyEDA and LCSC. Next, I'm going to build the PCB in KiCad.

![](https://fabricate.hackclub-assets.com/e96ad33aaeab188c2affaf0dd89effbe97aa32ba687e84023f44ae3df7b0b67b/image-png/PartsOrder.png)

**Total time spent: 2h 30m**

# October 15, 2026: Updated parts and started new part wiring
<!-- fabricate:entry 499 -->

I updated a few of the parts, specifically the microcontroller and barometer, I updated it to a better version of them. I also researched a little bit on drone flight controllers and what they need. I figured out that I need to add a way to communicate to the ESC, a magnetometer or GPS (or both).

I started on the wiring of the batter charger based on the datasheet.

Next, I will finish the wiring of the battery charger.

![](https://fabricate.hackclub-assets.com/71db466b8ee2219b79ccd59a4be813fa629d849e45ef847936c253c6ae2da08f/image-png/StartedWiring.png)

**Total time spent: 2h 30m**

# October 15, 2026 (entry 2): Finished wiring for battery charger.
<!-- fabricate:entry 500 -->

I finished the full wiring for the battery charger, now it's time to move onto the next parts like the sensors. I also researched a little bit more about ESC's and how to implement them into my current design.

![](https://fabricate.hackclub-assets.com/487586a81e356a435fb5e744180b47326d1b6ca23f267f096768e8bda94ce71b/image-png/FinishedBatteryChargerWiring.png)

**Total time spent: 2h**

# October 16, 2026: Finished wiring for buck-boost
<!-- fabricate:entry 547 -->

I finished the wiring for the next part, which is the 5V buck-boost. I also added in the correct parts for the inductors because they needed different models.

![](https://fabricate.hackclub-assets.com/62a59eb15e3580f432f81b6bf9e027bd31bd251bd7b14934d5ae8336a2a8e99d/image-png/VoltageRegulator.png)

**Total time spent: 54m**

# October 17, 2026: Added new parts
<!-- fabricate:entry 561 -->

I added in 3 new parts that I wanted. I added in a GPS, a LoRa module, and a magnetometer. The GPS is the NEO-M8U-06B, the LoRa module is the Ra-02, and the magnetometer is the LIS2MDLTR.

![](https://fabricate.hackclub-assets.com/fafee0831c7dbd88fef71e80fc2daaf1d8a96a7aa19140803893bc1cec0b7cb6/image-png/GPS_LoRa_MGN_Added.png)

**Total time spent: 1h**

# October 17, 2026 (entry 2): Finished wiring more components
<!-- fabricate:entry 589 -->

I finished wiring the 3.3 buck, barometer, and the IMU. With this, I'm completely finished with the power components and a good bit through the sensors. Next, I will finish wiring all of the sensors and work a little bit on LoRa and GPS.

![](https://fabricate.hackclub-assets.com/acaa99bff72158d58cb9740dc9ee3ad2e9b51eae3a509dd24dc80224715ce96f/image-png/3.3Buck_Barometer_IMU.png)

**Total time spent: 48m**

# October 18, 2026: Wired MicroSD and Magnetometer
<!-- fabricate:entry 625 -->

I finished wiring two more parts, the MicroSD and the magnetometer. I used SPI communication for the magnetometer instead of I2C like most of the other components. Next, I will wire the microcontroller.

![](https://fabricate.hackclub-assets.com/c3dafb204825a0ef604b6a2357227f9a1d8c3959ad1d8b54a989883334a52848/image-png/MicroSD_Magnetometer.png)

**Total time spent: 1h**

# October 18, 2026 (entry 2): Wired GPS
<!-- fabricate:entry 660 -->

I wired the GPS component for the flight controller, including adding in the antenna needed for it. It's using the SPI communication. Next, I will either wire the MCU or LoRa module and then I'm almost done. I don't know if I want to add in a way to connect a camera yet, so I'll have to figure that out soon.

![](https://fabricate.hackclub-assets.com/29b6e576c0a49da1b095d8a74c8726d7fffbe84aae5e999b00f5488ff1987377/image-png/GPSWiring.png)

**Total time spent: 1h 12m**

# October 21, 2026: Connected MCU
<!-- fabricate:entry 809 -->

I added in all of the connections for the MCU to peripherals in STM32CubeMX. I ended up using only one of the DIO pins from LoRa because I think that should be enough for all of the useful info I need. I still need to wire it in KiCad and a few other small components.

![](https://fabricate.hackclub-assets.com/23b51735b6b8736605dbbddba5dbf9105144bb0473789b790825342945a40848/image-png/MCUConnections.png)

**Total time spent: 1h 30m**

# October 23, 2026: Wiring MCU
<!-- fabricate:entry 1160 -->

I started on the MCU wiring, including adding in the buttons and crystals needed for it. Made sure I didn't miss any capacitors on important pins so it doesn't promptly explode in my face. I also added in the jst connecters for the ESC and camera (I decided to add it in).

![](https://fabricate.hackclub-assets.com/9198c4fdbfae8e402607a4e1cc4f97686d6d7395ff3e395209f38792ff37e535/image-png/StartedMCUWiring.png)

**Total time spent: 2h**

# October 24, 2026: Wired MCU and finished schematic
<!-- fabricate:entry 1227 -->

I finished wiring up the MCU and made the final touches to the schematic. Now, the only thing left to do is to route the PCB. I decided to use the RF_DIO1 pin as well and I changed to ESC pins from GPIO output to PWM generation channels.

![](https://fabricate.hackclub-assets.com/d9294a1a4d69774ef582f75deecb68472597fc7417a605d8d0ebb3cb96dbd688/image-png/FinishedSchematic.png)

**Total time spent: 2h**

# October 25, 2026: Switched Battery Chargers
<!-- fabricate:entry 1261 -->

I switched the battery charger I'm using from the BQ25883 to the BQ25887 so that I can get the cell balancing feature because it allows me to charge my battery using the USB safely. This also mean I had to go ahead and rewire everything in the schematic which was hard bc the battery charger is probably the most complex component I have (wiring wise).

![](https://fabricate.hackclub-assets.com/9c0758d8d6dffc4e4c92e5293f81ec1b835d0f647b72513617a87ac0caf62884/image-png/SwitchedBatteryChargers.png)

**Total time spent: 1h**

# October 28, 2026: Started PCB Design
<!-- fabricate:entry 1492 -->

I started designing the PCB. I placed all of the main components along with the parts connected to them. Next, I will organize the PCB and finalize the design.

![](https://fabricate.hackclub-assets.com/c6ae7106b16562d650ab7272e5c33a4c0afc14abe9ed7f1f0f1722c3dec18916/image-png/PCBDesignPart1.png)

**Total time spent: 1h**

# October 31, 2026: Started Routing
<!-- fabricate:entry 1771 -->

I started routing the PCB. I finished routing around half of the total components, and finalized the PCB layout. Next, I'll finish routing and do the ground plane.

![](https://fabricate.hackclub-assets.com/22255bbceeac10d996abfc5fe2ed8998d30ac41b19ee8121c869c0a37a68ae99/image-png/RoutingPart1.png)

**Total time spent: 2h**

# November 2, 2026: Redesign & Routing
<!-- fabricate:entry 1868 -->

I completely redesigned the board because I realized that some of my components were placed so far away from the MCU pins they needed to be connected to that it would be impossible to connect them. I had almost finished the routing when I realized this so I deleted all of it and I changed the board and started routing again.

![](https://fabricate.hackclub-assets.com/6e45c578d90ca92c8ad666bf84805a6cc2e09f57033c4a1b6159fc2a04af7221/image-png/Redesign%26Routing.png)

**Total time spent: 2h 30m**

# November 2, 2026 (entry 2): Finished PCB (minus silkscreen)
<!-- fabricate:entry 2063 -->

I finished the design and routing of the whole PCB so there aren't any more DRC errors that matter. The only ones left are errors complaining about hole width and clearance in the USB and MicroSD and warnings about the silkscreen. Next, I will finish the silkscreen.

![](https://fabricate.hackclub-assets.com/280d1039ab2f8960c6360432f8b2c95c39c4b6587817e492004728136f645039/image-png/PCBFinishedWithoutSilkscreen.png)

**Total time spent: 1h 30m**

# November 3, 2026: Finishing Touches
<!-- fabricate:entry 2098 -->

I finished organizing the silkscreen for the components and I added in the 3d models for all of the components so the 3D viewer now shows how the PCB will look after everything is on there.

![](https://fabricate.hackclub-assets.com/03e82c6b4d7508f2212c89754d39bb284df5fb964c9de40746c54c01649e62fa/image-png/FinishingTouches.png)

**Total time spent: 1h**

# November 4, 2026: Final Changes
<!-- fabricate:entry 2171 -->

I worked on the README.md a little bit and made the final changes. I realized that the LoRa module footprint wasn't correct so I had to change that and I made the labels for each component bigger and easier to read. I honestly did not know how much of a pain this was going to be and it ended up taking a lot longer than expected.

![](https://fabricate.hackclub-assets.com/ff0ac6b00d557aa647bcebd8b2ae8f9d813eb87ca24f36c86f685f2690edfd37/image-png/image.png)

**Total time spent: 3h 18m**

# November 8, 2026: Schematic Reviews
<!-- fabricate:entry 2400 -->

I worked on any review comments related to the schematic part of the project. I rewired the 5V Buck Boost and a little bit of the battery charger and the LSE. I made it look cleaner and easier to read as well.

![](https://fabricate.hackclub-assets.com/82a123abe6eb93a8649d16bcb62b16b35664b39c0ed6708450b0efc3054bf6c3/image-png/SchematicReviews.png)

**Total time spent: 1h 30m**

# November 10, 2026: Started Working on the Reviewed Design
<!-- fabricate:entry 2587 -->

I started working on a new version of the design that incorporates all of the changes that have been asked. I layed out the PCB for the most part and routed a few wires. I still have to rout the majority of them and also route the power plane.

![](https://fabricate.hackclub-assets.com/7f0fd6c01b19f07b1335e6812f418d47b246458b7d3cb2485f1f0c50b766c621/image-png/DesignV2Started.png)

**Total time spent: 2h**

# November 13, 2026: Wrote Firmware
<!-- fabricate:entry 2944 -->

I wrote all the firmware for the FC. Right now it just reads all of the sensors and outputs them to structs and variables which should be plenty for testing and calibration purposes (I'll have to calibrate sensors when I get the board). I plan to write all of the code for actually making the drone fly when I build the drone because I don't have any specs right now. I did make sure that the code won't blow anything up when I flash it for the first time so hopefully it won't.

![](https://fabricate.hackclub-assets.com/971f429e212aee88d6bff501ddcf363f4f9211c88470653c410681506728762d/image-png/FirmwareFinished.png)

**Total time spent: 3h**

# November 15, 2026: Design V2 Finished
<!-- fabricate:entry 3128 -->

I finished up the PCB layout and routing for the updated version. I made it a 4 layer PCB and recalculated the trace width for the 50 ohm impedence. Now, all that's left is to add in the 3D models for the render and submit.

![](https://fabricate.hackclub-assets.com/b68e78277616e80408d06cb19fda0dac5f9a976ef8b794b96cce9f409f0680b8/image-png/DesignV2Finished.png)

**Total time spent: 2h**

# November 16, 2026: Completed PCB
<!-- fabricate:entry 3240 -->

I'm fully done. Now I'm going to go ahead and resubmit this design after I get the price of the PCB. I realized I didn't have any mounting holes and I really don't feel like changing my whole design again bc I don't have space to add them now. And anyways I don't plan on mounting it that way. I'll probably mount it using a 3D printed enclosoure.

![](https://fabricate.hackclub-assets.com/62d7472c7e55c883831e3a0c31bb426a8d2a9885cc8338a5045b201ce390f307/image-png/Final3DModelV2_View2.png)

**Total time spent: 2h**

# December 3, 2026: Started Design V3
<!-- fabricate:entry 4589 -->

I started on the third version of this flight controller according to the reviewer's comments. I created a completely new layout from scratch. I added mounting holes and changed the layout of the regulators to match the recommended layouts. Also, a cool little upside of this new design is that all of the connectors are very close to each other so things will (hopefully) be easier to wire later on.

![](https://fabricate.hackclub-assets.com/464332aace9bea2d6bc0a7a4bdf513f3b1afed117652d53b224705049d4aa166/image-png/DesignV3Started.png)

**Total time spent: 3h 30m**

# December 14, 2026: Finished Design V3
<!-- fabricate:entry 6308 -->

I finished the 3rd version of the flight controller. It looks good although the parts are a lot closer to each other because of the mounting holes in the corners. I also changed the board layout again to accomodate for the size loss (this was very annoying to do with all of the bigger resistors+capacitors and sensetive components). Next I will route all of the components.

![](https://fabricate.hackclub-assets.com/1b11d119560c6afa87ab810de59f9819959d9d08ca735d197c7ed426325e53de/image-png/DesignV3Finished.png)

**Total time spent: 1h 30m**

# December 17, 2026: Design V3 Almost Done
<!-- fabricate:entry 6710 -->

I worked a lot on the routing for the third version. I tried my best to keep things a lot neater than the previous version so there are neighboring traces connect to the microcontroller together rather than going all over the place. Now all I have left is a few very annoying traces that need to go through multiple other front and back traces and then the fills for ground and power. I should be done soon and be ready to resubmit.

![](https://fabricate.hackclub-assets.com/596912cc650ac37e269fb1c20823cade3348a48efb145fb1b7dfa40ca1fa74df/image-png/DesignV3AlmostDone.png)

**Total time spent: 3h**

# December 19, 2026: Finished Design V3 (Minus Silkscreen)
<!-- fabricate:entry 6936 -->

I completed all of the routings and fills for the PCB design. Now there are zero unrouted tracks left and DRC looks good. The only things that are left to do now are to organize the silkscreen and to get it ready for production. Some of the routings were pretty annoying and I had to move components and existing traces around quite a bit but I got it done pretty well I think.

![](https://fabricate.hackclub-assets.com/84899959f2037defc567420e419e20305b601e9f95b82ffe8f02f7e6e8817113/image-png/DesignV3NoSilksreen.png)

**Total time spent: 1h 30m**

# December 28, 2026: Done With Silkscreen
<!-- fabricate:entry 8366 -->

I finished the silkscreen. What I did was I hid all of the silkscreens for components like capacitors and resistors since they were cluttering up the view and were extremely annoying to place effectively AND I really don't need to see the references for every single capacitor and resistor on the board. I moved the title and version number to the back so it doesn't collide with other things.

![](https://fabricate.hackclub-assets.com/17853bf6031e14a54ed1cfcbde6ee8b2445545e49eedc2859227af0c88faeabd/image-png/PCBDesign_Back.png)
![](https://fabricate.hackclub-assets.com/d4249c26b977d206fe513c712c5c4c08d355520d93340d86e7496a8e43ca06b2/image-png/PCBDesign_Front.png)

**Total time spent: 1h**

# December 28, 2026 (entry 2): Ready For Submission
<!-- fabricate:entry 8375 -->

I am finally done with the project! I went through, added in all of the 3D models for the components, downloaded gerbers, and got everything ready in JLCPCB (just to check prices and keep an order in my cart so I can easily order it later).  Everything looks good, time for submission!

![](https://fabricate.hackclub-assets.com/e96d9e74f45b54da7f99fae821635e69cdd4ad94ace48d8e7bbe9999bc40d898/image-png/3DModel_View1.png)
![](https://fabricate.hackclub-assets.com/353a9f95ce7728cee511c53ba526500d68327c58028225846d792bd3dd702268/image-png/3DModel_View2.png)

**Total time spent: 1h 30m**
