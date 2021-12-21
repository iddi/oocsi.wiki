## What is heyOOCSI
HeyOOCSI is a new oocsi feature to open up oocsi devices to Home-Assistant!
This allows you to control your prototypes and other smart devices more easily. Because it home assistant has a lot of integrations this makes your prototype compatible with even more data and actuators for you to work with. Create a new light switch for your brand new Philips HUE bulb or use your solar energy data to control your prototype!

## What is required?
For this project you need:
* a Homeassistant server (eg. Raspberry pi).
* An OOCSI compatible microcontroller

## Setting up home assistant

For heyOOCSI to work you need A device running home assistant and an oocsi device. To set-up Homeassistant check [this link.](https://www.home-assistant.io/installation/). After installing your fresh new homeassistant build you need to add the Oocsi component into the home assistant folder (the same folder as the **configuration.yaml** file).To add the oocsi server to homeassistant go to the supervisor section in the bottom left. After that in the add-on store click on the three little dots in the top right corner. Here click **add repository** and fill in this link:
https://github.com/Cyanogenbot/OOCSI-for-Homeassistant


