# BCOTI (Budget-Clip-On-Thermal-Imager)
This project is about building a Clip-On-Thermal-Imager (COTI) for Analog night vision goggles, similar to the Jerry-C, PAS29A/B, etc. yourself.

The current version uses a 256x192@12um sensor with a 9.1mm lens. This combined with the LZE039 and 25mm DCX lens, gives you a 1x 17°x13° thermal overlay in your NVGs.

Cropping it to a 13° circle is also an option by modifying the shape of the `Display_Spacer.step` model.

The unit is powered by a standard USB-C power source delivering 5v.

# User Manual

## Powering the unit
BCOTI by default needs a 5v USB-C power source. The cable you use must be USB-A to USB-C (C-to-C support coming with next PCB revision).

## Attaching it to an NV device
You'll need a mounting-adapter that fits your specific device, which then mounted on the rail of the BCOTI. The most common style mounts via a clamp right behind the front lens.

ensure that the BCOTI sits straight in front of your front lens, not doing so will cause the overlay not to be centred in the IIT view.

## Setting the brightness
1. With the unit attached to your NV device, turn it on
2. Turn the knob on the back to the lowest brightness position.
3. Set the display brightness to a level where the rectangle shape of the display is not just about not visible anymore, using the outer two buttons on the side of the unit.
4. Now turn up the knob on the back to the desired threshold level.

Setting the brightness may need to be done again if lighting conditions change.

## Switching modes.
By default, the unit will have three modes
- Outline
- Highlight (Outdoor)
- Highlight (Indoor)

To cycle through them, press the middle button on the side of the unit.

## Configuring new modes.

The BCOTI uses the Wi-Fi interface of the esp32 board to act as a web server to host a basic WebUI. To start the unit with Wi-Fi enabled, 

1. Insure the knob on the back is in the off-position.

2. Start holding down the middle button

3. Turn the knob on the back to the on-position

4. Continue holding the middle button for about 5s, then let go.

5. Open your phones Wi-Fi settings and connect to "BCOTI", the password is "wifipass1234"

6. Once connected Inside a web browser, open "192.168.4.1".

7. At the top you select the active preset, that the unit is showing, and to which you make changes.

8. In order for a preset to be available to be selected via the button, it must be active.

9. Once you made all your changes, reboot the unit to run it on the normal mode. Then use the push button to cycle through your active presets.

* If the local webpage won't load, try disabling your mobile-data, this is an issue with some OS that won't actually try and use the Wi-Fi network because it does not provide an internet connection. On IPhone this usually isn't an issue.

## Side effect "features"
Because of BCOTIs off-the-shelf parts nature, there are some features that might be confusing or annoying.

### Image orientation
Recent orders for the display, and those from the US-group-buy include a display driver which has the ability to mirror the image. This allows for digital alignment of the overlay, to make it easier to perfectly line up with your IIT image. 

Switching the image orientation of the driver is done via the brightness+ button. 

- Holding down the button for about 4s while the unit is on, will mirror on the X-Axis.

- Holding down the button before turning the unit on, and then holding continuing to hold it until you see the orientation change, switches the Y-Axis.

There is no way to lock the image origination, so in case you accidentally change it, you'll need to change it back via the same controls.

### Color modes.
The display driver has three colors modes, intended for standalone units. The modes are:

- Full-color
- Green
- Blue

To cycle through them, hold down the brightness- button for about 4s. For the BCOTI you always want to use the full-color mode (combined with WHOT from the camera module), as the other two modes also color in the background, instead of leaving it black.

# Bill-of-materials
Expect to pay about 400€ (EU) or about 500usd (US) for parts when buying in small quantities

If you do end up buying these parts, and are happy with the end result, I'd appreciate it if you supported my future work on this and similar projects via my [BuyMeACoffee page](https://buymeacoffee.com/jacob_otw)

Some of the links are affiliate links, which means I make a small commission on your purchase, at no added cost to you.

| Part                      | approx. Cost | Link                                                                                                                                                                                                                                                      | Comment                                                                                                                                                                                 |
|---------------------------|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Mini2_256 / CV256         | 200€         | [AliExpress (256x192 9MM CVBS option)](https://s.click.aliexpress.com/e/_c2RpGYWp)                                                                                                                                                                        | Only the 256 w/ 9mm (9.1mm) version will work, others won't be 1x with current setup. [Alternative listing, in case other one doesn't work](https://s.click.aliexpress.com/e/_c4DIGC77) |
| LZE039 OLED+Driver        | 98€          | [AliExpress (AV 3color option)](https://s.click.aliexpress.com/e/_oCvDQUx)                                                                                                                                                                                | Bare screen + AV driver. Is confirmed to come with firmware for digital alignment option via WebUI setting                                                                              |
| WaveShare Esp32c3         | 5€           | [AliExpress](https://s.click.aliexpress.com/e/_c4r1IKc5)                                                                                                                                                                                                  |                                                                                                                                                                                         |                                        |
| USB-C Port                | 1.5€         | [AliExpress ("6P Black" option)](https://www.aliexpress.us/item/1005005768848819.html)                                                                                                                                                                    |                                                                                                                                                                                         |
| Row of buttons            | 1€           | [AliExpress ("3 bit" option)](https://s.click.aliexpress.com/e/_c3XvcmrD)                                                                                                                                                                                 | There are two version that I'm aware of, that use different height buttons. One being 1.8mm, and the other 3.6mm. This listing should be the taller ones.                               |
| Pot w/ ON-OFF-switch      | 2.5€         | [AliExpress 5pc ("20K Ohm" option)](https://s.click.aliexpress.com/e/_omefAub)                                                                                                                                                                            | Can also be higher resistance value, for voltage divider, without current draw like here, it doesn't really matter                                                                      |
| M2x4 Screws (10x)         | 1.35€        | [AliExpress 50pc (M2 x 50pc, 4mm length option)](https://www.aliexpress.us/item/1005008314123679.html)                                                                                                                                                    |                                                                                                                                                                                         |
| M2x5 Screws (2x)          | 1.35€        | [AliExpress 50pc (M2 x 50pc, 5mm length option)](https://www.aliexpress.us/item/1005008314123679.html)                                                                                                                                                    |                                                                                                                                                                                         |
| M2x12 Screws (4x)         | 1.35€        | [AliExpress 50pc (M2 x 50pc, 12mm length option)](https://www.aliexpress.us/item/1005008314123679.html)                                                                                                                                                   |                                                                                                                                                                                         |
| M2x3 Heat Inserts (14x)   | 9.99€        | [AliExpress M2x3x3.5 option](https://aliexpress.com/item/1005006494200941.html)                                                                                                                                                                           |                                                                                                                                                                                         |
| M2 Nuts (2x)              | 1.53€        | [AliExpress 50pc](https://aliexpress.com/item/1005007694230467.html)                                                                                                                                                                                      |                                                                                                                                                                                         |
| 5mmD 25mmF DCX lens       | 41.61$       | [Edmund Optics](https://www.edmundoptics.com/p/5mm-dia-x-25mm-fl-uncoated-double-convex-lens/18171/) or [OptoSigma](https://www.optosigma.com/eu_de/catalog/product/view/id/41346/s/biconvex-lens-5mm-diameter-25-2mm-focal-length-uncoated/category/23/) | If you need help finding one, send me an email at jacob@otw-nv.de                                                                                                                       |
| 5x5x5mm right-angle-prism | 10€          | [AliExpress](https://www.aliexpress.com/item/4001089104491.html)                                                                                                                                                                                          |                                                                                                                                                                                         |
| 3mm Elastic band          | 3.13€        | [AliExpress ("3mmX5Meters" option)](https://s.click.aliexpress.com/e/_c2RD9zEl)                                                                                                                                                                           | should be between 2mm and 3mm thickness.                                                                                                                                                |
| 26AWG Silicone wire       | 10.29€       | [AliExpress ("26 AWG 60m" option)](https://s.click.aliexpress.com/e/_oFwRszV)                                                                                                                                                                             | Any 26AWG (or close to) silicone wire will work, would recommend least 3 unique colors though.                                                                                          |
| 1.25mm 5pin jst cable     | 2.69€        | [AliExpress ("5set 5pin" option)](https://s.click.aliexpress.com/e/_olXJtVt)                                                                                                                                                                              | The one that comes with the camera usually doesn't have the cables for UART. The color doesn't match the use-case here, so ignore them.                                                 |
| Heat shrink tubes         | 1.69€        | [AliExpress ("127pcs black Bagged" option)](https://s.click.aliexpress.com/e/_c3RdV28F)                                                                                                                                                                   | Only needed if you do the wiring without the V2.5 PCB                                                                                                                                   |

# Build-Guide

## 3d printed parts

If you're going to have these parts MJF printed (not recommended during beta), then feel free to use my [JLC3DP referral code](https://jlc3dp.com/?from=jacobotw)

1. Print the following parts
    - `Back_Body.step`
    - `x_Lens_Front_Body.step` (Print the one appropriate for the type of lens on your camera module)
    - `Display_Spacer.step`
    - `Periscope.step`
    - `Periscope_Cover.step`
    - `Knob_Cover.step`
    - Mounting ring for your specific NV unit (Found in the `CAD_Files/MountingClips` folder)

    as shown in the image below.
    
    Change the following
    1. Wall-loops to 3x
    2. Infill to about 22% to 35%

    <img src="Resources/3d_printed_parts_Pictures/Shell_Clip_and_CameraCage.jpg" alt="Main Body Parts" width="450"/>
    <br>

    Only the Front and Back part will necessarily need supports. You may want to manually add them via the slicer, even if the printed thinks it can bridge them.

2. Print the following parts out of TPU (I used 95A from Overture)
    - `TPU_Gasket.step` (optional)
    - `TPU_Lens_Cover.step` / `TPU_Lens_Cover.step_For_Use_With_Mesh.step` (depending on if you also have the metal mesh)
   
    Like shown in the image below

    <img src="Resources/3d_printed_parts_Pictures/TPU_Parts.jpg" alt="Main Body Parts" width="450"/>
    <br>
    Add supports to `TPU_Button_Cover.step`, I used Snug supports. 

## Electronics

<img src="Resources/Schematic_BCOTI_V2_5.png" alt="wiring_diagram" width="1000"/>

## Assembly

These are the required parts. If you build without the use of the carrier PCB, you'll have to make wire bundles; Check the schematic above.
<br>
The 4x wires for the buttons should be cut to a length of about 75mm
<img src="Resources/Assembly_Steps/MG6270.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6271.JPG" alt="wiring_diagram" width="1000"/>

Add a bit of solder on one of the corner solder pads. Attach the esp32c3 dev board as shown. Carefully lineup all the pads with the
castellated pins.
<img src="Resources/Assembly_Steps/MG6272.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6274.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6275.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6276.JPG" alt="wiring_diagram" width="1000"/>

Now solder the remaining pins to the pads. Inspect each connection to make sure the solder actually reached the pad, as it'll be harder to fix later once the pot is soldered on
<img src="Resources/Assembly_Steps/MG6277.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6278.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6279.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6280.JPG" alt="wiring_diagram" width="1000"/>

Prepare the wires
<img src="Resources/Assembly_Steps/MG6281.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6282.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6283.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6284.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6285.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6286.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6287.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6288.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6289.JPG" alt="wiring_diagram" width="1000"/>

Add the potentiometer. Insure it sits flush on the PCB
<img src="Resources/Assembly_Steps/MG6290.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6291.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6292.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6294.JPG" alt="wiring_diagram" width="1000"/>

Add solder to the pads where the wires will be attached.
<img src="Resources/Assembly_Steps/MG6295.JPG" alt="wiring_diagram" width="1000"/>

Tin the ends of the wires.
<img src="Resources/Assembly_Steps/MG6296.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6297.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6298.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6299.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6300.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6301.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6302.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6303.JPG" alt="wiring_diagram" width="1000"/>

Add solder to the holes of the button-pcb
<img src="Resources/Assembly_Steps/MG6304.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6305.JPG" alt="wiring_diagram" width="1000"/>

Melt the solder with the iron, and push the wire through from the other side
<img src="Resources/Assembly_Steps/MG6306.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6307.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6308.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6309.JPG" alt="wiring_diagram" width="1000"/>

Solder on the 5pin JST cable. Depending on your camera, you may need to cross over the RX / TX wires (black / red in this case)
<img src="Resources/Assembly_Steps/MG6310.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6311.JPG" alt="wiring_diagram" width="1000"/>

Solder on the 5x cables for the display driver.
<img src="Resources/Assembly_Steps/MG6312.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6313.JPG" alt="wiring_diagram" width="1000"/>

Solder on the 4x wires of the button-PCB ("kcom" is the common ground connection.)
<img src="Resources/Assembly_Steps/MG6314.JPG" alt="wiring_diagram" width="1000"/>

Try connecting your camera and display. Even without the firmware being flashed for the esp32, you should see the image on screen
<br>
If that works, go head and flash the firmware files to the esp32. Check if the Wi-Fi network appears (will be enabled on first boots, until you make a change in the settings).
Check if brightness adjustment via buttons + pot, as well as switching modes work.
<img src="Resources/Assembly_Steps/MG6315.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6316.JPG" alt="wiring_diagram" width="1000"/>

The following steps are optional!
<br>
Add conformal coating to the PCBs for weatherproofing. Be careful to not get any coating into the FPC or Hirose connector.
<img src="Resources/Assembly_Steps/MG6318.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6319.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6320.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6321.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6322.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6323.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6324.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6325.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6326.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6327.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6328.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6329.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6330.JPG" alt="wiring_diagram" width="1000"/>

Parts shown below are the parts for the body of the unit
<img src="Resources/Assembly_Steps/MG6331.JPG" alt="wiring_diagram" width="1000"/>

Add all the heated inserts
<img src="Resources/Assembly_Steps/MG6333.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6334.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6335.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6336.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6337.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6338.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6339.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6340.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6341.JPG" alt="wiring_diagram" width="1000"/>

Glue in the external USB-C Port, with the 5V (red) wire on the side of the hole for the pot.
<img src="Resources/Assembly_Steps/MG6342.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6343.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6344.JPG" alt="wiring_diagram" width="1000"/>

These are the optical components for the periscope
<img src="Resources/Assembly_Steps/MG6345.JPG" alt="wiring_diagram" width="1000"/>

Add them into the periscope. I use a small vise to hold the top cover on. Use a bit of superglue around the edge, then wipe it away.
Be sure not so get any onto the actual elements, or on the inside of the periscope, as the fumes will fog up the surfaces.
<img src="Resources/Assembly_Steps/MG6346.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6347.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6348.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6351.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6352.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6353.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6354.JPG" alt="wiring_diagram" width="1000"/>

If you conformal coated the PCBs, and the coating has solidified, add the break-out board back onto the camera.
<img src="Resources/Assembly_Steps/MG6357.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6358.JPG" alt="wiring_diagram" width="1000"/>

Put the display onto the front section of the housing, and add the camera. Be sure not to damage the EEPROM IC on the FPC cable
<img src="Resources/Assembly_Steps/MG6359.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6360.JPG" alt="wiring_diagram" width="1000"/>

Lock the camera in place via 4x M2x4 screws. Try to keep it centred in the cage, you may need to tilt it again later for proper alignment
<img src="Resources/Assembly_Steps/MG6361.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6362.JPG" alt="wiring_diagram" width="1000"/>

Add the display-spacer (not shown here), and attach the periscope.
<img src="Resources/Assembly_Steps/MG6363.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6364.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6365.JPG" alt="wiring_diagram" width="1000"/>

Solder on the external USB-C Port
<img src="Resources/Assembly_Steps/MG6366.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6367.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6368.JPG" alt="wiring_diagram" width="1000"/>

Add the silicone button cover of the buttons, and attach it to the back of the housing via 2x M2x5 Screws and 2x M2 nuts
<img src="Resources/Assembly_Steps/MG6369.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6370.JPG" alt="wiring_diagram" width="1000"/>

Slide the PCB into the housing
<img src="Resources/Assembly_Steps/MG6371.JPG" alt="wiring_diagram" width="1000"/>

Add the nut of the pot to secure the PCB inside, then (optionally) add a cover for the pot.
<img src="Resources/Assembly_Steps/MG6372.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6373.JPG" alt="wiring_diagram" width="1000"/>

Connect the display's FPC to the driver
<img src="Resources/Assembly_Steps/MG6374.JPG" alt="wiring_diagram" width="1000"/>

Connect the camera and driver
<img src="Resources/Assembly_Steps/MG6376.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6377.JPG" alt="wiring_diagram" width="1000"/>

Close the housing
<img src="Resources/Assembly_Steps/MG6378.JPG" alt="wiring_diagram" width="1000"/>

Done.
<img src="Resources/Assembly_Steps/MG6379.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6380.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6381.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6382.JPG" alt="wiring_diagram" width="1000"/>
<img src="Resources/Assembly_Steps/MG6383.JPG" alt="wiring_diagram" width="1000"/>
