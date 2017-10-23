## Pre-Setup

**BEFORE YOU READ HOW TO USE THIS APPLICATION, SETUP MPC!**

Make sure you setup Media Player Classic (go [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Setup-with-Media-Player-Classic))

# Accessing the Application

This application will automatically open when a media player with the Lightpack filter is opened (for example [MPC](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Setup-with-Media-Player-Classic)). At this point the application will be minimized to the tray. If you are not playing a video, you can double click the icon on your desktop.

![tray](https://i.imgur.com/MYC5H9Q.png)

To open the application, you can click the icon. To close it, you can right-click it and close the application. 

While the video player is running, closing the interface will minimize the application back to the tray. However if the video player is closed, the application will close as well (as long as it is in the tray).

# Using the Interface

## Lights

_These settings will take in affect when the USB is plugged in_

![Lights settings](http://i.imgur.com/RgAawWW.png)

1. **Enable Lights**: Switch button that will turn lights off or on

2. **Brightness**: sets the brightness of the leds (from 0%-100%)

3. **Transition Smoothness**: sets the smoothness when colors change

4. **Gamma Color Correction**: sets the gamma (0% is closer to white and 100% is saturated)

5. **Restore Defaults**: reset the the sliders to their default values

6. **Lights on Close**: on will leave your lights on when closing this or the video player, off will turn them off

## Positioning

_These settings will take in affect when the USB is plugged in_

![Positions settings](http://i.imgur.com/nku4VIM.png)

1. **Edit LEDs Positions**: When you hover over an LED, it will make all the other LEDs grey color and the one you hover is red. The rectangles show where the colors will be averaged to send to the lights at the back of the television.

2. **Fullscreen**: enter fullscreen mode to edit the LED positions

3. **Width Percentage**: this defines the width of the vertical LEDs (left and right)
   
   - Faster and more accurate when smaller

4. **Height Percentage**: this defines the height of the horizontal LEDs (top and bottom)
   
   - Faster and more accurate when smaller

5. **Restore Defaults**: reset the the sliders and LEDs to their default values

## Automation

![Automation settings](http://i.imgur.com/tCZ33Sn.png)

Attach URLs to run when the video **Plays**, **Pauses **or **Closes**. You can do clever things such as run IFTTT requests (instructions) to automate turning your lights on or off when watching videos (or run local server urls). It will execute a GET command for the URL provided. Also note that you must turn it on to use it and you can restrict it to a time window or allow it to run _anytime_.

1. **Event Url**: Enter a Url for this application to run when the event occurs.

2. **Time Window**: Specify a time to allow this rule to run.

3. **Enable/Disable**: This switch allows you to quickly turn off or on this rule.

4. **Delayed Time**: Some services like IFTTT has slow turn around and multiple events could run at once, allow each event to run by delaying the time between events. Default is 0 (time is in milliseconds).

## Connection

_These settings will only work when Media Player Classic or any other video player is running_

![Connection Settings](https://i.imgur.com/2EkGPcr.png)

The title bar says how many lightpack leds are connected.

1. **Lightpack is (not) connected**: this tells the user if the lights are connected to the interface

2. **Communication Port**: Change the port to communicate to the media player (leave at default)

3. **Multiple Lightpacks only**: Sometimes multiple Lightpack modules will be read in the incorrect order. Swap the modules (by dragging and dropping) here to force this app to read the modules in the new order without needing to repositioning all the leds in the other tab. 

   It will read 10 leds from each module in a row and if you setup your leds in order behind your tv and the suddenly the order is wrong, ie a set of 10 leds are swapped in the position of another 10 leds, then using this should fix the issue.

# Compatibility

- [Media Player Classic](http://mpc-hc.org/)
- [madVR](http://www.madvr.com/)
- [SVP](http://www.svp-team.com/)
- [Lav Filters](https://code.google.com/p/lavfilters/)

## Issues: Crashing, video flipped, not rendering

If the video doesn't work please file an issue.

If the video crashes after exits, video is flipped, or it is not playing or rendering video, please visit [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Setup-with-Media-Player-Classic#issues-with-mpc-and-other-filters)

