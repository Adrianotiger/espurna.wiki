The entire webpage is static, so you don't need a webserver. You can download it from github or launch it from the H801 module under /app.

![screenshot](https://github.com/Adrianotiger/espurna/blob/dev/images/app_1.jpg)
## Add Lights
To start, you need to add 1 or more lights.

Open the menu, press "Edit mode" and click on "Add light". Once added, the page will be reloaded.

## Configure lights
Open the menu and click on "Edit mode", now you will see a gear on the left side of the button. Click on this gear to open the light settings.

Available settings:
- Light name -> Identify the light with a name
- IP-Number  -> IP Address of the light module on your network
- ApiKey     -> Key used to communicate with your module
- Gamma      -> Gamma correction: if the brightness seems to be too high you can increase this value, so the brightness at 50% will seem lower to your eyes. If you want it brighter, you can set this value to 0.9 or 0.8.

Press "SAVE" and the settings are saved immediately in the cookies of your browser.

## Light buttons
When you start the application, every module will be requested. If it works, you should see the power on or power off button. If a module fails to be requested, the button will stay gray.

If you click on a working light, you can see 3 scrollbars and you can change the light settings. To power off the light, just click on the power icon on the right side of the button. 

If a module need too much to answer, you will see a loading ring on this button.

## Sliders
### Brightness
You can set the brightness of the light module by changing this slider. All 4 channels will be changed.

_Note: if at 50% the light is still too bright, you can increase the gamma value._
### Temperature
You can choose a warm or cold light with this slider. **This value will be sent to all modules!** So if you change the balance, every module will get this new value.
The 2 white channels are inverse proportional to the 2 yellow channels. At 100% only the white channels are active and at 0% only the yellow channels are active. At 50% all 4 channels have the same value (if the direction is on 50%).

### Direction
You can illuminate up, down or in both directions. With this slider, you can choose if the upper channels should be lighter or darker to the lower 2 channels. This slider will change the direction of a single module.

## Expert mode
If you press on "expert mode" in the menu, you will see some additional data in your page like: gamma correction, channel values and slider value.
