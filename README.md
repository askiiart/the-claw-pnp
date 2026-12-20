# The Claw - pick-and-place head

A relatively cheap way to do manual pick and place by converting a 3D printer.

![image](/assets/pnp-head.png)

## Control/software

This just uses whatever control and Pi camera streaming software you want. Personally I use an odd Klipper setup plus a bash script, which I'll upload once they're more polished.

## Assembly

Just print all the parts, then assemble it all together - it should be pretty self-explanatory, given the assembly image.

- The stepper motor controls the rotation of the components, and is screwed in from the top
- The solenoid controls vacuum on/off, that's not included on the head as it's extra weight as well as being hard to mount - put it near the air pump. Or just don't use it at all if you can get away with it, I don't know.
- There is a spring resting between the lower shaft and the roof, which is used to keep the component pressed down while allowing it to press into the bed without breaking anything..

## Wiring

Your wiring can vary significantly, but the only control besides just basic movement is turning the solenoid on/off. If your fan headers can provide enough current, that will be the easiest way to control it.

## Parts

| Item name               | Notes                                                                                | Price | Quantity | Link                                                                                    | Total |
| ----------------------- | ------------------------------------------------------------------------------------ | ----- | -------- | --------------------------------------------------------------------------------------- | ----- |
| NEMA 17 motor (XH)      |                                                                                      | 7.06  | 1        | https://www.aliexpress.us/item/3256808273084374.html                                    | 7.06  |
| Spring (40x13)          | Currently tested only with 45mm, 40mm has less force and is probably more apt though | 3.17  | 1        | https://www.aliexpress.us/item/3256808172121056.html                                    | 3.17  |
| 6x8 5m tubing           |                                                                                      | 5.46  | 1        | https://www.aliexpress.us/item/3256809523563550.html                                    | 5.46  |
| Air pump                | xpDIY recommends at least 3-3.5 LPM, this is 20-25... slightly overkill!!            | 11.4  | 1        | https://www.aliexpress.us/item/3256807520990953.html                                    | 11.4  |
| AF-65 camera            |                                                                                      | 4.65  | 1        | https://www.aliexpress.us/item/3256803200476731.html                                    | 4.65  |
| Solenoid                |                                                                                      | 5.88  | 1        | https://www.aliexpress.us/item/3256807858795768.html                                    | 5.88  |
| 8x12x3.5mm bearing      |                                                                                      | 2.51  | 1        | https://www.aliexpress.us/item/3256807442294068.html                                    | 2.51  |
| Blunt needles (nozzles) |                                                                                      | 7.99  | 1        | https://www.amazon.com/Dispensing-Industrial-Dispenser-Stainless-Adhesive/dp/B09CL4RB5X | 7.99  |
|                         |                                                                                      |       |          |                                                                                         |       |
|                         |                                                                                      |       |          |                                                                                         |       |
|                         |                                                                                      |       |          |                                                                                         |       |
| Total                   |                                                                                      |       |          |                                                                                         | 54.20 |
