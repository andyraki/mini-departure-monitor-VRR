# Illustrated Assembly Guide

This guide walks you through building the hardware step by step. See the main [README](../README.md) for the full parts list and software setup.

## Step 1: 3D Printing & Antenna
Print the shell, holder, lid, and buttons using the profiles linked in the README. Snap the small Wi-Fi antenna onto the board's U.FL connector.

![Printed parts overview](images/step-01-parts.jpg)
![Antenna attached to board](images/step-02-antenna.jpg)

## Step 2: Route Battery Cable
Push the battery extension wire through the inner housing channel into the lower battery bay.

![Routing the battery wire](images/step-03-cable-routing.jpg)

## Step 3: Insert ePaper Screen
Attach the ribbon extension to the 2.9-inch panel and lay the screen carefully into the front bezel.

![Display ribbon connection](images/step-04-display-cable.jpg)
![Placing the ePaper panel](images/step-05-display-insert.jpg)

## Step 4: Secure Display Frame
Press the printed retainer bracket behind the panel until the glass sits even with the front opening.

![Installing the display retainer](images/step-06-retainer.jpg)

## Step 5: Check Polarity & Wire Board
Seat the microcontroller board onto the rear carrier plate.

> **Warning:** Verify the red and black wire orientation on your extension lead before plugging it in. Swap the pins inside the JST housing if they do not match the board markings.

![Checking connector polarity](images/step-07-polarity-check.jpg)
![Board mounted on backplate](images/step-08-board-mounted.jpg)

## Step 6: Prep the Buttons
Place a strip of painter's or Kapton tape across the outside of the three button cutouts, then stick the printed keycaps onto the adhesive from inside.

![Taping the button slots](images/step-09-tape-outside.jpg)
![Keycaps held by tape](images/step-10-buttons-inside.jpg)

## Step 7: Slide in the Electronics
Guide the backplate assembly into the housing slowly so the tactile switches meet the keycaps cleanly. Remove the tape and test every click.

![Sliding board into case](images/step-11-slide-in.jpg)
![Checking button alignment](images/step-12-button-test.jpg)

## Step 8: Connect LiPo & Close Lid
Plug the 1-cell LiPo pack into the routed lead, tuck it into the base bay, and snap the bottom cover shut.

![Connecting the LiPo pack](images/step-13-battery-connect.jpg)
![Closing the base cover](images/step-14-lid-close.jpg)

## Step 9: Flash Firmware
Connect the device via USB-C and upload the code using PlatformIO, then follow the first-boot Wi-Fi setup in the [README](../README.md).

![USB-C flashing](images/step-15-usb-flash.jpg)
![Finished monitor running](images/step-16-finished.jpg)
