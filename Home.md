# Project
The fork is focused on the H801 controller with 4 channels (white up, yellow up, white down, yellow down) and an app to control the modules - many H801 controllers on the same network.

## Connections
![channels](https://github.com/Adrianotiger/espurna/raw/dev/images/h801_channels.png)

# Compile ESPurna
To compile this project, you need a lot of 3th-part library and board for the Arduino IDE.

You can find the complete tutorial on this page:

[ESPurna Arduino IDE](https://github.com/xoseperez/espurna/wiki/ArduinoIDE)

Once you downloaded everything, you need to create a file "custom.h" in the [config folder](../tree/dev/code/espurna/config)
 (maybe with your SSID and password, so you don't need to change it on each upload every time).


# The Web App

The web application is the core project of this fork. This app will allow you to control many H801 modules over a single webpage. This webpage can be hosted on the H801 itself (by adding /app to your host address or on a webserver).

## [How To Use The Web App](How-To-use-the-Web-App)

## [How Modify The Web App](How-To-use-the-Web-App)

