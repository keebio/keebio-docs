---
title: BDN9 LM
---

## Build Compatibility

This build guide is exclusively for the BDN9 LM, a low-profile macropad.

If you have the non-low-profile version, see the [BDN9 Rev. 3 Build Guide](bdn9-rev3-build-guide).

## Parts List

Get your parts ready:

* [BDN9 LM Kit](https://keeb.io/products/bdn9-lm-kit?utm_source=docs)
  * BDN9 LM PCB
  * Switch plate
  * Bottom plate with shroomie feet attached
  * Silicone support piece
  * ESD foam pad
  * 8 M2 4mm screws
  * 4 M2 5mm standoffs
* 9 [Low-Profile Kailh Choc Switches](https://keeb.io/collections/switches?filter.p.m.keyboard.switch_compatibility=Choc+V1+Low-Profile&filter.p.m.keyboard.switch_compatibility=Choc+V2+Low-Profile&sort_by=best-selling&utm_source=docs) - Choc V1 or V2
* 9 keycaps that fit your switches
* USB-C cable

![BDN9 LM kit parts with switches and keycaps](./assets/images/bdn9-lm/IMG_1757.jpeg)

:::info
The BDN9 LM only works with Choc V1 and V2 switches. MX switches will not fit. No soldering is needed, as the hotswap sockets come pre-soldered.
:::

## Build Steps Summary

1. Test PCB
2. Add switches
3. Test keys
4. Assemble case
5. Add keycaps

## Test PCB

Before starting assembly, plug the PCB into your computer with the USB-C cable. The RGB LEDs should light up. If they don't, check that you are not using a charging-only USB-C cable.

Unplug the PCB before moving on.

## Add Switches

First, make sure the ESD foam pad is on the underside of the switch plate, which is the side with the "BDN9 LM" label. Place the switch plate on top of the PCB with the label at the opposite end from the USB-C port, so that the foam pad lines up with the square metal pad near the top of the PCB.

![Switch plate placed on top of PCB](./assets/images/bdn9-lm/IMG_1753.jpeg)

Line up the switch pins with the hotswap socket holes, which are at the bottom of each key position. Starting with a corner, press down on the switch until it clicks into place, while supporting the hotswap socket from below with your fingers. This prevents the socket from separating from the PCB.

![Pressing in corner switch while supporting PCB from below](./assets/images/bdn9-lm/IMG_1754.jpeg)

Insert the rest of the switches the same way.

![Pressing in another switch with several already installed](./assets/images/bdn9-lm/IMG_1755.jpeg)

![All nine switches installed](./assets/images/bdn9-lm/IMG_1756.jpeg)

Check from the side that the switches are fully seated and that the PCB is parallel to the switch plate.

![Side view of PCB sitting parallel to switch plate](./assets/images/bdn9-lm/IMG_1758.jpeg)

## Test Keys

Before assembling the case, plug the USB-C cable in and test all of the keys, as it's easier to fix switch issues now than later. You can use the [Key Tester in VIA](via#key-tester-tab).

If a key is not working, pull the switch out and check for a bent pin. Straighten the pin if needed, then reinsert the switch with the pins lined up with the hotswap socket.

Unplug the cable once everything is working.

## Assemble Case

Attach a standoff to the underside of the switch plate at each corner, using 4 of the M2 screws inserted from the top.

![Standoff attached to underside of switch plate corner](./assets/images/bdn9-lm/IMG_1759.jpeg)

Flip the board over and place the silicone support piece over the hotswap sockets. The tab goes over the USB-C port, and the hole lines up with the reset button.

![Silicone support piece on back of PCB with standoffs at all four corners](./assets/images/bdn9-lm/IMG_1760.jpeg)

Place the bottom plate on top of the standoffs with the logo facing you. The reset hole in the bottom plate should line up with the reset button on the PCB.

![Bottom plate in position with reset hole lined up with reset button](./assets/images/bdn9-lm/IMG_1761.jpeg)

Screw the bottom plate into the standoffs with the remaining 4 screws.

![Bottom plate attached with screws at all four corners](./assets/images/bdn9-lm/IMG_1762.jpeg)

## Add Keycaps

Add keycaps to all of the switches.

![Assembled BDN9 LM with keycaps](./assets/images/bdn9-lm/IMG_1763.jpeg)

Plug it in and type away!

![Completed BDN9 LM plugged in with RGB lit up](./assets/images/bdn9-lm/IMG_1764.jpeg)

## Remapping/Reprogramming Board

Looking to remap your board? The stock firmware on the BDN9 LM already has VIA support enabled, so you can use [VIA](via.md) to remap your keys without having to reflash the board. See our guide for [remapping your keyboard](remapping-keyboard) for more information.

For reference, the BDN9 LM PCB uses a STM32L443 microcontroller.

## Changing or Turning Off RGB LEDs

You can control the RGB LEDs, including turning them off, with the [RGB settings in VIA](via#lighting).
