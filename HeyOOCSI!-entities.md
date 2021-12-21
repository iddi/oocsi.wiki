## Create a HeyOOCSI device:

To integrate OOCSI with home-assistant we need to create a heyOOCSI device:

---
### python
```python
from oocsi import OOCSI
o = OOCSI('testHeyOOCSI', 'localhost')
prototypename = o.heyOOCSI()
```
### Arduino
```c++
oocsi.connect("devicename", "server IP", "ssid", "password");
OOCSIDevice prototypename = oocsi.heyOOCSI("prototypename");
```
## OOCSI Properties:

Add some extra information so everyone knows who they're talking with. such as creator information.

---
```python
prototypename.addProperty(propertyName, propertyValue)
```

TBD. Will be finished after device page is intergrated

## OOCSI Location:

Add a location for later location based systems.

---

```python
prototypename.addLocation(location_name, latitude, longitude)
```

Contains location data of the device, currently not implemented properly in home assistant. Requires Latitude and Longitude values as a float to create a detailed location.

## OOCSI Entities:

Now the real deal, These lines will add the real functionality to your prototype, pick one you are interested in!

---

## **Sensor:**

Create a sensor that sends data to home-assistant.

---
```python
prototypename.addSensor(Name, OOCSI Channel, Type, Unit, Default value, icon)
```

[Sensor parameters](https://www.notion.so/8f29cf0c6bbf402290fbccb774be916c)

## **Number input:**

Create a number input in home-assistant.

---

```python
prototypename.addNumber(Name, OOCSI Channel, Min-Max, Unit, Default value, icon)
```

[Number parameters](https://www.notion.so/2210cea9884d42138dc037bae4f81c49)

### Output:

```python
{"value", <value>}
```

## **Binary sensor:**

Create a binary sensor display in home-assistant.

---

```python
prototypename.addBinarySensor(Name, OOCSI Channel, Sensortype, Default state, icon)
```

[Binary sensor parameters:](https://www.notion.so/ab39d8f6044c4f529c9344e523549c67)

## **Switch:**

Create a digital switch in home-assistant.

---

```python
prototypename.addSwitch(Name, Switchchannel, Switchtype, Default state, icon)
```

[Copy of Binary sensor parameters:](https://www.notion.so/8d5da9f520e34a18abc2ae7b11178426)

### Output:

```python
{state,<True/False>}
```

## **Light:**

Create a digital light remote in home-assistant.

---

```python
prototypename.addLight(Name, OOCSI Channel, Ledtype, Spectrum, Default state, Default brightness, Miredminmax, icon)
```

[Light parameters:](https://www.notion.so/ef783aa9f1934f27a158454e3369a08e)

### Output:

```python
**"When using RGB/RGBW/RGBWW strips and a rgb spectrum"**
**"colourRGB":<R,G,B>, 
"colourRGBW":<R,G,B,W>, 
"colourRGBWW":<R,G,B,WarmWhite,ColdWhite>:

"When using RGB/RGBW strips and a cct spectrum":
"colorTempInRGB":<R,G,B>:

"When using white lights":
"brightnessWhite":<brightness white state>

"When using cct lights":
"colorTemp": <warm, cold>**

**"combined with state and brightness":**
{"brightness":<brightness>,"colourRGB()":<R,G,B>,state:<True/False>}
```

## OOCSI sayHi:

After creating the prototype properties we need to submit everything.

---

```python
prototypename.sayHi()
```

This command sends the device properties to home-asssistant and makes your device good to go!

# Example:

```python
from oocsi import OOCSI
import time

# oocsiConnection
o = OOCSI('testHeyOOCSI', 'localhost')

# create OOCSIDevice -----------------------------------------------------------------------------

# default name for device:
device = o.heyOOCSI()

# named device (for multiple digital oocsiDevices):
# device = o.heyOOCSI("my_first_device")

# create entities for the device:

# TODO document calls 
device.add_binary_sensor_brick("sensor_name", "sensor_channel", "sensor_type", "sensor_default")
# TODO document calls 
device.add_binary_sensor_brick("sensor_name2", "sensor_channel2", "sensor_type", "sensor_default")
# TODO document calls 
device.add_switch_brick("switchname", "sensor_channel", "switch", "false", "lightbulb")

# TODO add all remaining calls 

# TODO add example for property

# TODO add example for location
 

# don't forget to send the description off to the OOCSI server
device.sayHi()

# -----------------------------------------------------------------------------------------------

# run normal device-OOCSI communication 
while 1:
    message = {}
    message['state'] = True
    o.send('sensor_channel', message)
    time.sleep(2)
    message2 = {}
    message2['state'] = False
    o.send('sensor_channel', message2)
    time.sleep(2)
    # wait and continue
```