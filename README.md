# V0 Rainbow Serial

This is a simple mod of Maple Leaf Maker's [Stealth Bed Front](https://github.com/MapleLeafMakers/Stealth_Bed_Front)

 ![Serial plaque with rainbow barf](./Images/IMG_20251003_220939433.jpg)

I used the [Voron Font](https://github.com/VoronDesign/Voron-Extras/tree/main/Font), you'll need it if you want the Voron look. You can edit the text in fusion, or you can use your slicer's text tool.

It can be printed with a single pause-at-layer or by stacking split parts with glue, you could probably extrude all the way through the blank plaque and stick those in to the bumper body. I used polystyrene modelling cement to assemble, but a solvent like DCM without a filler or cyanoacrylate should work.

I used the [Klipper LED Effect](https://github.com/julianschill/klipper-led_effect) plugin to make it all work and [this config](https://github.com/tanaes/whopping_Voron_mods/blob/main/LEDs/Rainbow_Barf_Logo_LED/Code/stealthburner_led_effects_barf.cfg) as a starting point, cutting out the nozzle references. It's kind of woven into the other LED code I have going on and a bit of a mess, but I'll share something if and when I get something good. 

What I want is LED effects when I'm poking at the printer but as soon as it pushes plastic the high load effects go away and I get some solid colour status lights and decent lightign of the print. And a disco when it completes successfully.