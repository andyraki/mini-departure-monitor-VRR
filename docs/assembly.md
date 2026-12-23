# Illustrated Assembly Guide

This guide walks you through building the hardware step by step. See the main [README](../README.md) for the full parts list and software setup.

## Step 1: 3D Print Parts & Glue the Solid Rod
Print the shell, holder, lid, and buttons using the profiles linked in the README. For easier disassembly later, drill a small hole into the lower end of the solid rod. Then, glue the upper end of the solid rod into the front bezel.

![Overview of 3D-printed parts](images/step-00-parts.jpg)
![Solid rod with drilled hole](images/step-01-rod-hole.jpg)
![Solid rod glued into front bezel](images/step-01-rod.jpg)

## Step 2: Attach the Antenna
Snap the small Wi-Fi antenna onto the board's U.FL connector and bend the cable neatly around the narrow edge.

![Antenna attached to the board](images/step-02-antenna_1.jpg)
![Antenna cable bent around to the other side](images/step-02-antenna_2.jpg)

## Step 3: Route the Battery Cable Through the Hollow Rod
Push the battery extension wire through the internal channel of the hollow rod.

![Routing the battery wire through the hollow rod](images/step-03-cable-routing.jpg)

## Step 4: Attach the Ribbon Extension
Connect the ribbon extension cable to the 2.9-inch display panel.

![Display ribbon connection](images/step-04-display-cable.jpg)

## Step 5: Insert the ePaper Screen
Carefully seat the screen into the front bezel.

![Placing the ePaper panel into the bezel](images/step-05-display-insert.jpg)

## Step 6: Secure the Display Frame
Press the 3D-printed retainer bracket behind the panel until the glass sits flush with the front opening.

![Installing the display retainer](images/step-06-retainer.jpg)

## Step 7: Route the Battery Cable Through the Main Housing
Push the battery extension wire through the main housing. 

> **Warning:** Verify the red and black wire orientation on your extension lead before plugging it in. Swap the pins inside the JST housing if they do not match the board markings.

![Checking connector polarity](images/step-07-polarity-check.jpg)

## Step 8: Mount & Wire the Board
Seat the microcontroller board onto the rear carrier plate. Plug in the battery connector and the screen extension cable.

![Board mounted on the backplate](images/step-08-board-mounted.jpg)

## Step 9: Prep the Buttons
Place a strip of painter's or Kapton tape across the outside of the three button cutouts, then stick the printed keycaps onto the adhesive from the inside.

![Keycaps held in place by tape](images/step-09-buttons-inside.jpg)

## Step 10: Slide in the Electronics
Guide the backplate assembly slowly into the housing so the tactile switches align cleanly with the keycaps. Remove the tape and test every button click.

![Sliding the board into the case from the front](images/step-10-slide-in_front.jpg)
![Sliding the board into the case from the back](images/step-10-slide-in_back.jpg)

## Step 11: Route the Battery Cable Through the Base
Push the battery extension wire through the base housing.

![Sliding the battery cable through the base](images/step-11-battery-connect.jpg)

## Step 12: Assemble the Rods & Base Housing
Position the rods between the top housing and the base housing, then secure the assembly with a screw. Alternatively, you can glue all the rods directly to the housings.

![Securing the rod with a screw](images/step-12-rod-screw_2.jpg)

## Step 13: Connect the LiPo Battery & Close the Lid
Plug the 1-cell LiPo battery pack into the routed lead, tuck it into the base bay, and snap the bottom cover shut.

![Connecting the LiPo pack](images/step-13-battery-location.jpg)
![Closing the base cover](images/step-13-battery-close.jpg)

## Step 14: Flash the Firmware
Connect the device via USB-C and upload the code using PlatformIO, then follow the first-boot Wi-Fi setup instructions in the [README](../README.md).
